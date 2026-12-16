# humming-notes

鼻歌から曲を作る Claude Code プラグイン。ブラウザで鼻歌を録音して楽器のノートに変換し、重ね録りして MP3 / WAV / MIDI に書き出す。このリポジトリはプラグインを 1 つ持つマーケットプレイスでもある。

使い方（スキルを使う側の手順、`project.json` の仕様、清書や音作りの判断基準）は [SKILL.md](plugins/humming-notes/skills/humming/SKILL.md) が正。ここにはスキル自体を開発するときに必要なことだけを書く。

## 構成

```
.claude-plugin/marketplace.json            マーケットプレイス定義
plugins/humming-notes/.claude-plugin/      プラグイン定義
plugins/humming-notes/skills/humming/
  SKILL.md              Claude 向けの手順書（ユーザーに見える挙動を変えたら必ず更新）
  scripts/humming.mjs   ローカルサーバー兼 CLI
  scripts/analyze.mjs   鼻歌 → ノート変換、遅延計測（純粋関数）
  scripts/shared.mjs    プロジェクトの正規化、楽器一覧、実効ノート、MIDI 生成
  scripts/i18n.mjs      ページと CLI の文言（英語が基準、日本語あり）
  scripts/selftest.mjs  テスト
  web/                  録音・再生・書き出しページ（app.js が本体）
humming-projects/       曲データ。Git 管理外
```

役割分担は「即時性が要るものはブラウザ、判断が要るものは Claude、ファイルと外部取得はサーバー」。ページと Claude は `project.json` を共有し、Claude が書き換えるとページが約 1.5 秒で読み直す。

## コマンド

```bash
node plugins/humming-notes/skills/humming/scripts/selftest.mjs      # テスト。変更後は必ず通す
node plugins/humming-notes/skills/humming/scripts/humming.mjs serve --open
claude plugin validate .
```

npm 依存はない（Node 18 以上）。ビルドもない。`package.json` を足さないこと。

## 設計上の約束

- **`analyze.mjs` `shared.mjs` `i18n.mjs` はブラウザと Node の両方で動かす。** サーバーが `/lib/` として配信し、ページが import する。Node 専用 API や DOM を使わない。
- **再生と書き出しは同じ経路を通す。** `scheduleProject` と `buildMaster` を、実時間の `AudioContext` と `OfflineAudioContext` の両方で使う。片方だけに音の処理を足すと、聞いた音と書き出した音が食い違う。乱数を使う処理（リバーブの残響、揺らぎ）は種を固定して毎回同じ結果にする。
- **ノートの時刻は 2 種類ある。** `project.json` の `notes[].t` は録音基準（`offsetMs` 適用前）。CLI の `curve` の表示と `set-notes` の入力は曲の時刻（`offsetMs` 適用後）。実際に鳴る位置は `effectiveNotes()` が決めるので、再生・書き出し・MIDI は必ずこれを通す。
- **文言はコードに直接書かない。** ページと CLI の文言は `i18n.mjs` にキーで登録し、`t('キー', {値})` で取り出す。英語（`en`）が基準で、日本語（`ja`）には同じキーと同じ `{プレースホルダー}` を必ず用意する。`index.html` の固定文言は `data-i18n` / `data-i18n-title` で指定する。サーバーがページに返すエラーは `code` を付け、ページ側で `err.<code>` に訳す。キーの過不足、未定義のキー、`i18n.mjs` 以外に残った日本語は `selftest.mjs` が検出する。
- **`normalizeProject()` が項目の番人。** 知らない項目は捨てられる。プロジェクトやトラックに項目を足すときは、既定値と正規化をここに書く。サーバーも保存時にこれを通すので、足し忘れるとページの保存で項目が消える。
- **元データを消さない。** 録音は `takes/` に残し、清書前のノートは `original` に退避する。ユーザーがいつでも戻せることを保つ。
- **開いている曲はサーバーの実行中に変わる。** ページから曲を切り替え・作成・複製・改名できる（`/api/songs`）。サーバーは開いた曲のフォルダ名を `humming-projects/.current` に書き、CLI は `--project` がなければそれに従う。ページは切り替え後に再読み込みして、前の曲の録音や取り消し履歴を持ち越さない。
- **書き出しはページが行う。** MP3 と WAV はブラウザでレンダリングしてサーバーに保存する。CLI の `export` は開いているページへの依頼なので、ページが閉じていると動かない。MIDI だけはサーバー単体で作れる。

## はまりどころ

- **サーバーは起動時に `scripts/*.mjs` を読み込む。** `humming.mjs` `shared.mjs` `analyze.mjs` `i18n.mjs` を変えたらサーバーを再起動する。`web/` 以下と `/lib/` の配信は毎回ディスクから読むので、ページの再読み込みだけでよい。古いサーバーのまま新しい項目を保存すると、その項目が消える。
- **マイク録音は自動テストできない。** ページは `window.humming` を公開している。`addTake(Float32Array, サンプルレート, 開始秒, 楽器)` に合成した波形を渡すと、録音後と同じ経路を通せる。`renderMix()` のあと `mixPeak` で再生時のピークがわかる。実マイクでの確認はユーザーに頼む。
- **Claude は音を聞けない。** 音の変更はレベル、左右の相関、帯域ごとのエネルギーなど数値で確かめ、良し悪しはユーザーの感想で決める。計測には ffmpeg などを使う（入っていなければ、その確認はできないと伝える）。
- **サーバーの止め方。** 前面で動かしているなら Ctrl+C。バックグラウンドなら、ポート（既定 4173）を使っているプロセスを調べて止める（Windows は `taskkill`、macOS / Linux は `kill`）。
- **遅延補正は機器の性質。** 値は `project.json` の `latencyMs` に入るが、ブラウザの localStorage にも記憶し、新しい曲に引き継ぐ。
- **音源は初回にネットから取得する。** `~/.cache/humming-notes/soundfonts/<セット>/<楽器>/` にキャッシュされる。取得できない楽器は簡易シンセ音になる。ドラム（`drums`）は例外で、サーバーは何も取得せず、ページが合成音で鳴らす。ライセンスが明記されたドラムキットが見つかっていないためで、取得するコードも素材もリポジトリに入れない。`soundfonts/drums/<番号>.mp3` に置かれたファイルがあればそれを配信するだけで、置く手順は SKILL.md の「ドラムのサンプルを入れる」にある（ユーザーに確認してから Claude が行う）。
- **`web/vendor/lame.min.js`** は LGPL の lamejs を無改変で同梱したもの。編集しない。同じフォルダのライセンス文書も一緒に配る。

## 進め方

- ページと CLI の文言は英語と日本語の両方を `i18n.mjs` に書く。README は英語（`README.md`）と日本語（`README.ja.md`）の両方を更新する。SKILL.md は日本語。コード中のコメントとコミットメッセージは英語。ユーザーへの返答はユーザーの言語に合わせる。
- 機能を足したら、`selftest.mjs` にテストを足し、ブラウザで実際にページを動かして確かめる。
- ユーザーに見える挙動や `project.json` の項目を変えたら、同じコミットで SKILL.md と README（両言語）を更新する。
- ユーザーの曲データを大きく書き換える前に、同じフォルダへ `project.json` をコピーして退避する。
