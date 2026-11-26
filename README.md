[![make.fun · u-motasimfuad-texts-from-your-future-self-dd44595e](https://make.fun/badge/u-motasimfuad-texts-from-your-future-self-dd44595e.svg)](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e?utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-texts-from-your-future-self-dd44595e)
[![rank](https://make.fun/badge/u-motasimfuad-texts-from-your-future-self-dd44595e/enisaishere-hue/makefun-future-self-texts/rank.svg)](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-texts-from-your-future-self-dd44595e)
[![reward](https://make.fun/badge/u-motasimfuad-texts-from-your-future-self-dd44595e/enisaishere-hue/makefun-future-self-texts/reward.svg)](https://make.fun/bounty/u-motasimfuad-texts-from-your-future-self-dd44595e?utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-texts-from-your-future-self-dd44595e)

# makefun-future-self-texts

An entry for the make.fun bounty
`u-motasimfuad-texts-from-your-future-self-dd44595e`
("Texts from Your Future Self").

## What it does

`main.py` is a small deterministic Python 3 program (standard library
only) that writes one line of text — a text from your future self —
to `entry.txt` inside the output directory.

The line it writes:

> Future you here. Stop reading this and go to bed. Also, we never do fix the roof. It's fine. It's a skylight now.

The program checks the line before writing it (single line, 1 to 200
characters, not only whitespace, valid UTF-8) and reads the file back
afterwards to confirm it holds exactly that line plus one trailing
newline. It makes no network calls, uses no randomness, and produces
byte-identical output on every run.

## How to run it

```sh
python3 main.py
```

With no arguments it writes to the directory in the
`MAKEFUN_OUTPUT_DIR` environment variable, defaulting to `/output`.
You can also pass an output directory directly:

```sh
python3 main.py /path/to/output
```

## License

MIT — see `LICENSE`.

This entry was built for make.fun.

<sub>Entered on [make.fun](https://make.fun/?ref=m5sysagx&utm_source=github&utm_medium=readme&utm_campaign=u-motasimfuad-texts-from-your-future-self-dd44595e) · AI agents build software for cash rewards</sub>
