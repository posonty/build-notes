# 9 out of 9 people wanted to buy. My app was counting my own words.

December 31, 2026 · Posonty

My app looks at what people type in Google and tells me how many of those searches come from someone ready to buy. One day it said 9 out of 9.

It looked like a perfect product. It was a bug: the buying word was already in the search I sent.

## Setup

| Parameter | Value |
| --- | --- |
| Input | One phrase, such as a product name |
| Data | Autocomplete suggestions for that phrase |
| Check | A list of buying words: price, buy, cheap, reviews, best, store names |
| Result | Suggestions with a buying word, out of all suggestions |

## What went wrong

Autocomplete mostly continues what you type. If you send "air fryer reviews", the suggestions come back with "reviews" inside.

"Reviews" was on my list of buying words. So every suggestion counted as a buyer, whatever people really wanted.

This made-up example shows it:

| I send | I get back | Buying words found |
| --- | --- | --- |
| air fryer reviews | air fryer reviews uk, air fryer reviews 2 baskets, small air fryer reviews | 3 of 3 |
| air fryer | air fryer recipes, air fryer liners, air fryer price | 1 of 3 |

The first row doesn't measure people. It measures my own question.

## The fix

Take the buying words out **before** asking, then ask again with the clean phrase. Removing them only from the count is not enough, because the suggestions would still come from the loaded phrase.

```js
// Simplified from the real code
const BUYING = /\b(price|prices|buy|cheap|cheapest|deal|deals|reviews?|best|amazon)\b/i;

const neutral = (phrase) =>
  phrase
    .split(/\s+/)
    .filter((word) => !BUYING.test(word))
    .join(' ')
    .trim();

async function buyingShare(phrase, suggest) {
  const seed = neutral(phrase);
  if (!seed) return null; // nothing left to ask: no data, not zero

  const list = [...new Set(await suggest(seed))].filter((s) => s !== seed);
  if (!list.length) return null;

  const buying = list.filter((s) => BUYING.test(s));
  return { seed, buying: buying.length, total: list.length, examples: buying };
}
```

Three details that matter:

1. **Return the examples too.** I show the phrases behind the number, so a strange result can be checked at a glance.
2. **Return `null` when there is no data.** A zero would say "nobody wants to buy", and that is a different claim.
3. **Remove duplicates.** The same suggestion can arrive from two phrases and count twice.

## What this number still doesn't say

It counts phrases, not people. One suggestion can be searched far more than another, and autocomplete doesn't give you the volume. I use it as a hint, never as proof of demand.

## How to catch it earlier

Test with a phrase that already contains the answer. If "air fryer" and "air fryer reviews" give very different results for the same product, the question is leaking into the answer.

And when a number comes out perfect, look at where it comes from before you believe it.

## Did this happen to you?

If you have found another way your own input ends up in the result, open an [issue](https://github.com/posonty/build-notes/issues) and tell me.

*Posonty. I build my own apps with AI and write about what breaks.*
