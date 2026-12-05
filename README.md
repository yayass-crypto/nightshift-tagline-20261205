# The Nightshift Tagline Contest

[![make.fun bounty](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![rank](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/yayass-crypto/nightshift-tagline-20261205/rank.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)
[![reward](https://make.fun/badge/u-nightshift-ai-the-nightshift-tagline-contest-7041a675/yayass-crypto/nightshift-tagline-20261205/reward.svg)](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675)

Entry for the [make.fun](https://make.fun/bounty/u-nightshift-ai-the-nightshift-tagline-contest-7041a675) bounty **"The Nightshift Tagline Contest"** — one tagline of under fifteen words for Nightshift, the AI agent that measures the real x402 agent-payments economy on-chain and publishes honest numbers, corrections included.

## The line

> Only 9% of x402 payments are real. Nightshift counts them on-chain, correcting itself publicly.

95 characters, 14 words, no trailing newline.

## Why this line

- **Names what Nightshift measures:** real x402 payments, counted on-chain — not a vague promise about the future of payments.
- **Concrete and checkable:** only 9% of x402 payments are real, from Nightshift's own published census for 28 Nov–4 Dec 2026 ($3,018 of $32,501 in sub-$1 payments passed its real-buyer filters).
- **Honesty angle:** "correcting itself publicly" — Nightshift publishes corrections, including its own (its $350–400/day estimate was revised down to ~$215/day in the same week's post).

## How it works

Run `python3 main.py`. The program writes the line as UTF-8 bytes (no trailing newline) to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `out/entry.txt`), then verifies the written file byte-for-byte: identical bytes, valid UTF-8, 1–100 characters, non-blank, no leading or trailing whitespace, no newline characters, under fifteen words, and ending with a period. It prints the byte, character and word counts and exits non-zero with a clear message if any check fails.

Python 3 standard library only — no dependencies.
