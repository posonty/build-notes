# A million views and almost no likes: when an ad looks like a hit

December 31, 2026 · Posonty

My app looks at the videos on a topic and tells me if people are interested. Some topics looked huge because of one or two videos with 800,000 or a million views.

Those videos had almost no likes and no comments. They were probably ads, and my app was calling them demand.

## Setup

| Parameter | Value |
| --- | --- |
| API | YouTube Data API v3, `videos.list` |
| Parts | `snippet`, `statistics` |
| Fields | `viewCount`, `likeCount`, `commentCount` |
| Question | Is there real interest in this topic? |

## Why this happens

Views paid for in Google Ads can show up in the public counter. YouTube calls them [YouTube public views](https://support.google.com/youtube/answer/2375431).

The Data API gives you the public total. It has no field that tells you which part was paid. For a video that isn't yours, you can only look for signs.

My app also used the average, and one giant video is enough to pull an average up.

## The fix

Two changes: set the suspicious videos apart, and use the median.

```js
// Simplified from the real code
const num = (x) => (x === undefined ? null : Number(x));

function looksPaid({ viewCount, likeCount, commentCount }) {
  const views = num(viewCount);
  const likes = num(likeCount);
  const comments = num(commentCount);

  if (views === null || likes === null) return false; // hidden is not zero

  const likeRate = likes / views;
  if (views >= 15000 && likeRate < 0.001) return true;
  return views >= 50000 && comments === 0 && likeRate < 0.005;
}

function median(values) {
  if (!values.length) return null;
  const s = [...values].sort((a, b) => a - b);
  const m = s.length >> 1;
  return s.length % 2 ? s[m] : (s[m - 1] + s[m]) / 2;
}

function topicViews(videos) {
  const paid = videos.filter(looksPaid);
  const organic = videos.filter((v) => !looksPaid(v));
  return {
    typical: median(organic.map((v) => Number(v.viewCount))),
    counted: organic.length,
    possibleAds: paid,
  };
}
```

In plain words, a video is set apart when:

| Views | Likes | Comments |
| --- | --- | --- |
| 15,000 or more | Fewer than 1 per 1,000 views | Any |
| 50,000 or more | Fewer than 5 per 1,000 views | Zero |

These are the limits I use for short sales videos. They are my own rule of thumb, not a YouTube number. Check them against videos you know before you copy them.

## What the difference looks like

Five made-up videos on one topic:

| Video | Views | Likes |
| --- | --- | --- |
| A | 4,000 | 120 |
| B | 6,000 | 150 |
| C | 9,000 | 300 |
| D | 12,000 | 260 |
| E | 1,000,000 | 200 |

- Average of all five: **206,200 views**
- Median without video E: **7,500 views**

The first number says "everybody wants this". The second one is what a normal video gets.

## Say "possible ad", not "ad"

A video can have few likes for other reasons, and a paid video can have plenty of likes. So my app never says it as a fact. It puts them in their own group called "Possible ads", keeps them visible and doesn't add them up.

Hidden likes need care as well. If `likeCount` is missing, treat it as unknown. If you turn it into a zero, you will accuse a normal video.

## Did you find a better signal?

If you use other limits or another sign, open an [issue](https://github.com/posonty/build-notes/issues) and tell me what kind of videos you tested.

*Posonty. I build my own apps with AI and write about what breaks.*
