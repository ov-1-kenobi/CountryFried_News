# Country Fried. News

A retro TV newscast for your U.S. House district, in a terminal window on your own PC.

It gathers open local, statehouse and national sources, plus public reaction, sorts them into
stories, and has an animated ASCII cast read them aloud with rolling captions. Everything runs on
your computer: no account, no API key, no subscription.

**[Download the latest demo](https://github.com/ov-1-kenobi/CountryFried_News/releases/latest)**
(Windows 10/11, 64-bit, about 130 MB)

## The cast

- **Don McGutchen**, the local anchor, reads your district's news.
- **Mona Bigglesworth**, the national correspondent, takes over for the national stories, and has
  an opinion about every one of them.
- **Trace DeLine**, the investigator, takes the questions you type or ask aloud as assignments and
  reports back with what she found.

## What it does

- Covers any U.S. House district. Indiana's 9th is listed first; pick another at the first run
  or press `D` on air.
- Reads each story aloud with a neural voice (or a Windows voice), with captions that keep rolling
  when you mute it.
- Takes questions: press `Space` and ask by microphone, or `T` and type. The desk reading the
  story answers what it can; the rest goes to the investigator.
- Follows your interests: tick the areas and topics to gather (local, state, politics, business,
  sports and more) and add one of your own for each district.
- Refreshes itself every 30 minutes, hour, 4 hours or day, and keeps the stories it has gathered
  so you can scroll back through them.
- Switches between English and Spanish with `E`.
- Shows where the news came from: `S` puts the district's sources on a board beside the anchor.
- Puts a cap from the district on the anchor with `H`.
- Stands upright for a phone: `--hot` is a tall view with the anchor above the teleprompter, and
  `--record` saves it as a 1080 x 1920 video (see [Phone-sized videos](#phone-sized-videos)).

## Getting started

1. Download the zip from the [latest release](https://github.com/ov-1-kenobi/CountryFried_News/releases/latest).
2. Unzip it anywhere.
3. Double-click `CountryFried_News.exe` in the unzipped folder.

The first run asks which state and district to cover, then goes on air. `QUICKSTART.txt` in the
folder has the rest.

**Windows will warn you the first time.** The program is not code-signed yet, so Windows
SmartScreen shows "Windows protected your PC": choose **More info**, then **Run anyway**. A PC with
Smart App Control switched on will refuse to run it.

### What you need

- Windows 10 or 11, 64-bit. Nothing else to install.
- A terminal window of at least 100 columns by 30 rows. Windows Terminal, which Windows 11 opens by
  default, is recommended.
- Optional: [Ollama](https://ollama.com) running on the same PC, for better summaries and answers.
  `CountryFried_News setup` offers to install it and download the models. Without it the anchor
  still reads the news, in plainer summaries.
- Optional: a microphone, for asking questions by voice. The speech model (about 150 MB) downloads
  itself the first time.

### Keys

| Key | What it does |
|---|---|
| `Left` / `Right` | previous / next story |
| `Space` | interrupt and ask a question by microphone |
| `T` | type a question |
| `P` | replay the current story |
| `M` | mute / unmute the voice |
| `I` | choose your interests |
| `D` | change state and district |
| `E` | Spanish / English |
| `F` | how often the news refreshes |
| `S` | the district's sources |
| `B` | the stories kept; there, `Up` / `Down` choose one and `Space` marks it "do not read" (left out of the lineup) or takes the mark off |
| `Z` / `L` | check in with the investigator / her case files |
| `H` | a cap from the district |
| `Q` | quit |
| `Tab` | in the tall view (`--hot`): a menu of every key |

`CountryFried_News --help` lists every key and option. `CountryFried_News doctor` checks the voice,
the microphone, Ollama and every news source, and is the first thing to run if something looks wrong.

## Phone-sized videos

Open a terminal in the folder you unzipped (type `cmd` in the folder's address bar) and run:

```
CountryFried_News watch --hot                       the tall view: anchor above, teleprompter below
CountryFried_News watch --story 3 --record promo    save story 3 as promo.mp4, then stop
CountryFried_News watch --record evening            record the whole show until you press Q
```

- `--hot` makes the window tall and narrow (60 columns by 53 rows) and puts it back afterwards.
  Every key is listed down the left edge, and `Tab` opens a menu of them.
- `--story 3` starts on story 3 of the stories you last watched - the number shown in the header
  (`STORY 3/10`) and in the list `B` brings up - without gathering the news again.
- `--record promo` saves `promo.mp4` in the folder you are in: 1080 x 1920, the size phones,
  Instagram, TikTok and Shorts use. The sound is whatever your PC plays while it records, so close
  anything else that makes a sound. Nothing else needs to be installed.
- For OBS, add a Window Capture of the window named "Country Fried. News".

## This is a demo

The download is a demo build of the whole program, with two differences:

- A **DEMO** ribbon runs round the edge of the screen.
- Each run writes a **usage log** into the `_logs` folder beside the program, so its makers can see
  which features get used and where things go wrong.

**Nothing is sent anywhere.** The logs stay on your PC unless you choose to send them. A log holds
which keys were pressed, which stories were heard or skipped, how long things took, and warnings
and errors. It never holds what you type or say, your interests, the news itself, or your name.
`DEMO.txt` in the folder has the full list, and each log is a plain text file you can read.

## About the news

The stories come from public sources run by other people and are shortened and read by software,
including language models. They can be wrong, incomplete or out of date: check anything that
matters against the original source. The cast are fictional characters and their opinions are
entertainment. Country Fried. News is not affiliated with any government office, news organization
or source it reads.

## Feedback

Found a bug, or something that was confusing? Open an
[issue](https://github.com/ov-1-kenobi/CountryFried_News/issues). A zip of the `_logs` folder
helps a great deal; issues are public, so read a log before you attach it.

## License

Copyright (c) 2026 Country Fried LLC. All rights reserved. The program is free to try and the demo
may be shared unchanged; see [LICENSE.txt](LICENSE.txt). The source code is not public. The
third-party software inside the package is listed, with its licenses, in
`THIRD-PARTY-NOTICES.txt` in the download.
