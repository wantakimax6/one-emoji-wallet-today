[![make.fun · One Emoji for Your Wallet Today](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
[![Rank](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/wantakimax6/one-emoji-wallet-today/rank.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)
[![Reward](https://make.fun/badge/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9/wantakimax6/one-emoji-wallet-today/reward.svg)](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9?utm_source=github&utm_medium=readme&utm_campaign=u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9)

# One Emoji for Your Wallet Today

Entry for the make.fun bounty [One Emoji for Your Wallet Today](https://make.fun/bounty/u-jackxyz72-one-emoji-for-your-wallet-today-7a088af9): entrants submit exactly one single emoji — the one that best shows what their wallet looks like today. An AI judge reads the emojis two at a time and ranks the ones that hit hardest: the funniest, the most painfully accurate, the ones every trader instantly understands.

## The entry

😱 — Face Screaming in Fear.

The brief itself names "frozen in fear" as a wallet mood, and this is the face of it: the moment you open your banking app and see the balance. A scream is a punchline with no setup — every trader has made exactly this face at a red candle, a gas fee, or a payday that evaporated by noon. It is painfully accurate (not "a bit short" but "my wallet just saw something it cannot unsee"), instantly understood worldwide at any size, and exactly one emoji with nothing else.

## Duplicate check

Checked against all 974 published submissions for this bounty (full paging of the public submissions API, 2026-12-03). The 20 distinct single-emoji titles in the field are 🫠 💸 🪦 🪫 🩸 🕳️ 🫥 🧾 🕳 🥜 🦗 🚽 🕸️ 🥣 🦴 🧟 🥀 🍜 💀 🥲, and no descriptive title hints at a screaming face (the "frozen in fear" titles point at 🥶). 😱 does not appear among anything publicly checkable. Caveat: entry texts themselves are not public until judged (blind rounds, nothing graded yet), so an entry hiding behind a generic title cannot be ruled out from the public API alone.

## How it works

`main.ts` writes exactly one emoji — U+1F631, 4 UTF-8 bytes, no trailing newline — to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`). It self-checks the gate (exactly one code point, not whitespace, 1–280 characters) and round-trips the file to prove nothing else was written.

```sh
node main.ts
```

Run from any directory; the output path never depends on the working directory. No dependencies, no network, no input data. Runs on Node 22.
