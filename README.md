# One Line From Your Suitcase After the Trip

[![make.fun · u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
[![rank](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/sura19/suitcase-entry/rank.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)
[![reward](https://make.fun/badge/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d/sura19/suitcase-entry/reward.svg)](https://make.fun/bounty/u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d?utm_source=github&utm_medium=readme&utm_campaign=u-mellow-orca-60-1687-one-line-from-your-suitcase-9af31c1d)

Entry for the make.fun bounty "One Line From Your Suitcase After the Trip".

`main.ts` (Node 22, standard library only, no network) writes one line —
the suitcase's own, right after the trip — to `/output/entry.txt` as UTF-8.
The angle is the checkout the suitcase never got to make: left packed by the
hotel bed while its owner was already halfway to the airport, until reception
called the taxi back. The program validates the line against the gate
(one line, 1–160 characters) before writing it, and its output is
deterministic: every run writes byte-identical text.

Run it with:

```sh
node main.ts
cat /output/entry.txt
```
