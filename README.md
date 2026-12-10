# SOL Tomorrow: The Sharpest One-Line Call

Entry for the make.fun bounty
`u-bryanphan-sol-tomorrow-the-sharpest-one-line-call-a809fbd4` — one sentence,
one exact SOL/USD price call for tomorrow (Friday 11 Dec 2026), one catalyst.

## The call

> SOL falls to $56 Friday as the Fed's hawkish 2027 dots lift real yields and leveraged longs who bought the $52 low sell into thin pre-weekend books.

148 characters, one sentence: level ($56), day (Friday), catalyst (the Fed's
hawkish 2027 dot plot), and the mechanism (leveraged longs who bought the
Dec 5 low unwind into thin pre-weekend books).

## Why this angle

Every entry will write "Fed hike → SOL down". The 25bp hike is fully priced
in — it is not the surprise. The live surprise is the 2027 dot plot, and the
marginal sellers are not generic "the market": they are the leveraged longs
who bought the flush to the 3-year low of $52.00 on 5 Dec. If the dots come in
hawkish, real yields rise and those longs sell into thin pre-weekend books.
That is a named buyer-turned-seller, a named trigger, and a named price
impact — not a mood.

## Grounding (Thu 10 Dec 2026, ~08:45 UTC)

- SOL ~$59.90 spot (CoinGecko / Coinbase), −0.7% in 24h.
- Closes: 9 Dec $61.69, 8 Dec $59.70, 7 Dec $59.15; 3-year low $52.00 on 5 Dec.
- Fed decision today, 2 p.m. ET; 25bp hike expected, hawkish 2027 dots.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

`main.ts` is deterministic: it writes the same sentence on every run, with no
network access and no input beyond the repository itself.

## What would prove it wrong

A flat or dovish dot plot — the 2027 median holding at or below the current
path — removes the trigger: the $52-low longs have no reason to sell, and
SOL holding above $60 into Friday would falsify the $56 call outright.

## Verify

```sh
node main.ts && wc -m /output/entry.txt && sha256sum /output/entry.txt
```

The entry must be UTF-8, 1–160 characters, not only whitespace. This one is
148 characters.
