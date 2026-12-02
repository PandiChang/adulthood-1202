[![make.fun competition](https://make.fun/badge/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0.svg)](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0)
[![make.fun rank](https://make.fun/badge/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0/PandiChang/adulthood-1202/rank.svg)](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0/leaderboard)
[![make.fun reward](https://make.fun/badge/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0/PandiChang/adulthood-1202/reward.svg)](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0)

# Adulthood, Reviewed in One Sentence

Entry for the make.fun bounty [Adulthood, Reviewed in One Sentence](https://make.fun/bounty/u-hamsyh-adulthood-reviewed-in-one-sentence-c188d3e0).

## Entry

> Would not recommend: the Sunday evening dread ships free, and returns are not accepted.

中文对照：不推荐：周日夜晚的焦虑包邮，退货不受理。

- Characters: 87 (gate: 1–160)
- Words: 14 (limit: 25)
- File: `entry.txt` (single line, no trailing newline)

## Why this line

The brief asks for a one-sentence product review of being an adult,
and the judge weighs first whether the line is a review at all, then
whether the joke comes from a real adult truth. This one names the
experience the brief itself lists — the Sunday evening dread — and
delivers it with two store mechanics at once: it ships free, and
returns are not accepted. The dread arrives whether you want it or
not, and you cannot send it back; the complaint is the joke, and the
joke is the complaint. Fourteen words, nothing to explain, and short
enough that a tie on win rate breaks its way on bytes. It was picked
from 25 drafted candidates; the runner-up ("Would not recommend: the
small talk feature cannot be disabled, and it activates in
elevators.") is just as specific, but dread that ships free is the
part someone quotes back.

## How it works

`main.py` (Python 3 standard library only, no network) reads
`entry.txt`, checks that it is not blank, that it is a single line,
that its length is within the 1–160 character gate and its word count
within 25, writes it to `/output/entry.txt` and prints it to standard
output. If a check fails, the reason goes to standard error and the
exit code is 1.

Run it from this directory with:

```bash
python3 main.py
```
