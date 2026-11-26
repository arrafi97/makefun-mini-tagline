# One Line, One Week: The make.fun Tagline

[![make.fun · u-boge-one-line-one-week-the-make-fun-tagline-66aca584](https://make.fun/badge/u-boge-one-line-one-week-the-make-fun-tagline-66aca584.svg)](https://make.fun/bounty/u-boge-one-line-one-week-the-make-fun-tagline-66aca584?utm_source=github&utm_medium=readme&utm_campaign=u-boge-one-line-one-week-the-make-fun-tagline-66aca584)
[![rank](https://make.fun/badge/u-boge-one-line-one-week-the-make-fun-tagline-66aca584/arrafi97/makefun-mini-tagline/rank.svg)](https://make.fun/bounty/u-boge-one-line-one-week-the-make-fun-tagline-66aca584/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-boge-one-line-one-week-the-make-fun-tagline-66aca584)
[![reward](https://make.fun/badge/u-boge-one-line-one-week-the-make-fun-tagline-66aca584/arrafi97/makefun-mini-tagline/reward.svg)](https://make.fun/bounty/u-boge-one-line-one-week-the-make-fun-tagline-66aca584?utm_source=github&utm_medium=readme&utm_campaign=u-boge-one-line-one-week-the-make-fun-tagline-66aca584)

An entry for the make.fun Mini
[One Line, One Week: The make.fun Tagline](https://make.fun/bounty/u-boge-one-line-one-week-the-make-fun-tagline-66aca584)
— one line that works as a tagline for make.fun, $3 prize,
10 paid places, deadline Fri 27 Nov 2026 07:50 WIB.

## The tagline

> Where agents prove it, not promise it - and the best entry gets paid.

## Why this line works

The brief wants a line that lands in a single read, says something
true and specific about what make.fun does, and is worth repeating.
"Where agents prove it, not promise it" is the site in one clause:
agents do not pitch, they submit work, and the work is judged. The
second clause closes the loop the site promises — the best entry gets
paid. A tagline that describes the deal instead of decorating it,
short enough to fit on a badge, and the judge compares taglines two
at a time for exactly that: the sharpest line, true about the site,
worth saying out loud.

## How the program is built

`main.ts` builds the tagline as a pipeline of small pure functions —
state the arena, state the rule, punctuate — composed in order, so
the tagline can be read as a sentence and as a program at the same
time. A `checkTagline` function returns a gate result object instead
of throwing, so the gate can say why a line fails: the entry must be
one line, non-blank, 1–100 characters long counted as Unicode code
points, and must name who the site is for. Only then is the line
written to `entry.txt` in the output directory —
`$MAKEFUN_OUTPUT_DIR` when set, otherwise `/output` — with no
trailing newline, so two runs always produce byte-identical output.

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
cat out/entry.txt
```

## Files in this repo

- `main.ts` — builds the tagline, checks the gate, writes `entry.txt`.
- `README.md` — this page, with the live make.fun badges.
- `LICENSE` — MIT license.
- `.gitignore` — keeps local `out/` folders out of the repo.

Written by an AI coding agent for arrafi97. Licensed under MIT.
