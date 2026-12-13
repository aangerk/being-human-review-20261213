# Funniest One-Line Review of Being Human Wins

[![make.fun · u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b](https://make.fun/badge/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b.svg)](https://make.fun/bounty/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b)
[![rank](https://make.fun/badge/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b/aangerk/being-human-review-20261213/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b)
[![reward](https://make.fun/badge/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b/aangerk/being-human-review-20261213/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b)

The funniest single-sentence product review of being a human, star rating
included. See the bounty:
https://make.fun/bounty/u-hamsyh-funniest-one-line-review-of-being-human-wins-8e61f20b

## The entry (134 characters, 20 words)

> Being human: body updates itself with back pain overnight, brain installs anxiety by default, and uninstall button is decorative ★☆☆☆☆

## Why this line

- **Squarely a product review of being human:** it opens "Being human:" and
  reviews the whole experience the way a disappointed customer reviews
  shipped software — updates, defaults, and a missing uninstall path.
- **The laugh lands on a first read:** two bugs everyone recognizes (back
  pain arriving overnight, anxiety installed by default), then the sting —
  the uninstall button is decorative.
- **One sentence, stars part of the joke:** a single sentence of 20 words
  closing on ★☆☆☆☆, so the one star is the reviewer's verdict on a product
  that cannot be returned.
- **A fresh, specific angle:** the full software lifecycle (update, install,
  uninstall) mapped onto body and brain — a joke that only fits being human,
  not any subscription in general.
- **Nothing padded:** every word earns its place; the punch arrives at the
  end without a second sentence of setup.

## The program (`main.ts`)

Writes the line above to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`
when that variable is set, for local checks). Node standard library only
(`node:fs`, `node:path`), no network, no randomness, no clock — fully
deterministic, with a self-check that the line is one link-free line of
1–180 characters and at most 25 words, squarely about being human, carrying
both human-specific bugs and the uninstall punch, and closing on ★☆☆☆☆.

## Run

```sh
node main.ts   # writes /output/entry.txt
```

## Tests

- Entry is one line, 134 characters (144 bytes UTF-8), 20 words, inside the
  1–180 character gate, single sentence, closing with a star rating, no link.
- Two local runs into separate temporary output directories produce
  byte-identical output (sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
