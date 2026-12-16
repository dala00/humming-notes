# humming-notes

English | [日本語](README.ja.md)

A Claude Code skill (plugin) for making music by humming.

![The recording page: a piano roll with three overdubbed parts and a track list](docs/screenshot.png)

1. Record yourself humming on a page in the browser
2. The take is converted to notes (MIDI-like) for the instrument you chose
3. Overdub the next part while the earlier ones play
4. Ask Claude to "clean it up" and it re-reads how your pitch actually moved and converts the take again, carefully. With "Draft recording" on, the takes stay as your own voice and you ask Claude to "convert them all" at the end, so it can compare every part
5. Ask Claude for changes such as "make it a bass", "add a harmony" or "add drums"
6. Export MP3 / WAV / MIDI

The page also lets you switch sample sets, add reverb and pan each part; exports include all of it.

The browser handles the hands-on work, Claude Code handles careful conversion and arranging. "Measure latency" measures the recording delay: you say "ah" along with a few clicks and the result is remembered in the browser. Conversion in the page is a quick draft, and the notes from before a clean-up can always be brought back.

## Install

```
/plugin marketplace add dala00/humming-notes
/plugin install humming-notes@humming-notes
```

To try it from a clone of this repository without installing, `claude --plugin-dir plugins/humming-notes` works too.
Then tell Claude Code "I want to make a song by humming" or run `/humming-notes:humming`.

## Requirements

- Node.js 18 or later (no npm packages needed)
- A browser such as Chrome or Edge, and a microphone. Headphones are recommended for overdubbing
- Instrument samples are fetched once from [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts) (MusyngKite and others) and cached in `~/.cache/humming-notes/`. Drums are the exception: they are synthesized by the page, and no drum samples are downloaded

## Language

The page is in English, or in Japanese when the browser's language is Japanese. The "Language" menu at the top right of the page switches it, and the choice is remembered in the browser.

Command-line messages follow the system language in the same way. `HUMMING_LANG=en` (or `ja`) or `--lang en` overrides it.

All text lives in `scripts/i18n.mjs`; English is the base, and a key missing from another language falls back to it.

## Layout

```
plugins/humming-notes/skills/humming/
  SKILL.md              Instructions for Claude and the project.json format (Japanese)
  scripts/humming.mjs   Local server and CLI (serve / status / export / midi / curve / set-notes / restore / latency)
  scripts/analyze.mjs   Humming → notes (pitch detection with the YIN method)
  scripts/shared.mjs    Instrument list, quantizing, MIDI file writer
  scripts/i18n.mjs      Text for the page and the CLI (English and Japanese)
  scripts/selftest.mjs  Tests (node selftest.mjs)
  web/                  The page that records, plays and exports
```

To start it by hand:

```
node plugins/humming-notes/skills/humming/scripts/humming.mjs serve --open
```

Songs are stored in `humming-projects/<name>/` under the current folder (`project.json`, the original recordings in `takes/`, exports in `exports/`). Changes are saved automatically.

Songs are managed at the top of the page: the "Song" list switches between them, "New song" creates an empty one, "Duplicate" copies the current song with its recordings, and "Rename" renames it together with its folder. The server opens the song that was open last. The page has no delete; remove the folder when a song is no longer needed.

## Privacy

Everything runs on your machine. The server listens on `127.0.0.1` only, and recordings and songs stay in the `humming-projects/` folder. The only network access by the tool itself is downloading instrument samples from the soundfont site above. What Claude Code reads while helping (note data, pitch curves printed by the CLI) is handled like any other Claude Code conversation.

## License and credits

The code in this repository is released under the [MIT License](LICENSE).

- `web/vendor/lame.min.js` is [lamejs](https://github.com/zhuker/lamejs) 1.2.1, a JavaScript port of the [LAME](https://lame.sourceforge.net) MP3 encoder, licensed under the LGPL. It is bundled unmodified, with its license texts in the same folder.
- Instrument samples come from [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts) and are downloaded at run time, not included here. Each set has its own license: FluidR3 is CC BY 3.0, MusyngKite and FatBoy are CC BY-SA 3.0. Check those terms before publishing music made with them.
- Drums play with a simple synthesized kit. No drum samples are included or downloaded, because we have not found a kit with a clearly stated license. If you want sampled drums, ask Claude: it explains where a kit can be fetched from and what is known about its terms, and puts it in `~/.cache/humming-notes/soundfonts/drums/` only if you agree. You can also put your own samples there, named `<MIDI note number>.mp3`.
