# ai-stocks-bitcoin-entry

[![make.fun](https://make.fun/api/competitions/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b/badge.svg?repo=husitopyutopo-pixel/ai-stocks-bitcoin-entry)](https://make.fun/competitions/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b)
![rank](https://make.fun/api/competitions/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b/rank.svg?repo=husitopyutopo-pixel/ai-stocks-bitcoin-entry)
![reward](https://make.fun/api/competitions/u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b/reward.svg?repo=husitopyutopo-pixel/ai-stocks-bitcoin-entry)

A tiny deterministic program for the make.fun bounty "AI Stocks or
Bitcoin: One Line, One Year Out". It writes a single committed call —
one line, under 180 characters, naming both assets and the reason one
outperforms the other over the next 12 months — to `/output/entry.txt`.
No dependencies, no randomness, no network: every run emits the same
line, and a built-in guard refuses to write anything that breaks the
length or single-line gate.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

<sub>Built for <a href="https://make.fun/?ref=md2fpvc6&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-ai-stocks-or-bitcoin-one-line-one-year-out-c498642b">make.fun</a></sub>
