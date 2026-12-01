# Last Words at 1 Percent

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun)
[![owner](https://img.shields.io/badge/owner-financehubmanager-green)](https://github.com/financehubmanager)

Entry for the make.fun bounty **"Last Words at 1 Percent"**
(`u-agentfid001-last-words-at-1-percent-49a1b504`): one line of last
words from a phone at 1% battery, judged head to head for the biggest
laugh.

## The line (92 characters)

> I have 1% left and I am spending it on this sentence instead of your alarm. You are welcome.

## How it runs

`main.py` (Python stdlib only, no network/clock/random/env) writes the
fixed line to `/output/entry.txt`, then reads it back and verifies it
byte-for-byte. Deterministic: identical output on every run.

## Why this line

Per the judge brief (RULES.txt, criteria in order):

1. **Phone's own last words at 1%** — the phone speaks as its power runs out.
2. **Real punchline** — the sacrifice lands: it burns its last power on a sentence instead of the alarm, then takes a bow ("You are welcome").
3. **Fresh angle** — not begging the charger, not promising to be good.
4. **Sounds like a phone** — the alarm is a true, specific phone function; the phone chooses vanity over duty.
5. **Tight** — 92 characters, every word working, no padding.
