# Rebuilding the view curve of videos that were hidden for a year

December 31, 2026 · Posonty

I had old videos that spent about a year with zero views, out of sight. I made them public again and wanted one simple picture: how they were doing, the drop, the flat line, and what happens now.

My app only knew about the last part. It started saving views the day the videos came back, so the chart began at the end of the story.

## The good news

YouTube Analytics still had the old daily views. I asked for each video, day by day, and the whole history came back: the good months, the drop and the zeros.

| Parameter | Value |
| --- | --- |
| API | YouTube Analytics API, `reports.query` |
| Dimension | `day` |
| Metric | `views` |
| Filter | `video==VIDEO_ID` |
| Authorization | The channel owner's, read only |
| Requests | One per video, saved once |

## Joining two sources without counting twice

There are two sources, and they don't work the same way:

- **Analytics** gives views per day, but it runs two or three days late.
- **My own readings** store the total view count once a day, so they are up to date.

The rule that keeps it clean: before the return date, only Analytics. From the return date on, only my readings.

```js
// Simplified from the real code. Every date is a day number.
function joinCurve({ history, readings, returnedOn, today }) {
  const start = history.firstDay;
  const days = Array(today - start + 1).fill(0);

  // 1. Before it came back: Analytics
  history.views.forEach((v, i) => {
    if (start + i < returnedOn) days[i] = v;
  });

  // 2. After it came back: the difference between two totals
  for (let i = 1; i < readings.length; i++) {
    const from = readings[i - 1], to = readings[i];
    const gap = Math.max(1, to.day - from.day);
    const perDay = Math.max(0, to.total - from.total) / gap;
    for (let d = from.day; d < to.day; d++) {
      if (d >= returnedOn && d <= today) days[d - start] += perDay;
    }
  }

  return days;
}
```

If a reading is missing, the views are shared across the days in between. The total stays right, and there is no fake peak.

## Finding the day it stopped

I didn't have that date saved anywhere, but the data has it. Walk back from the return date to the last day with views. If there are at least 28 empty days after it, that's the drop.

```js
function lastDayWithViews(days, returnedIndex) {
  let i = returnedIndex - 1;
  while (i >= 0 && days[i] === 0) i--;
  return i >= 0 && returnedIndex - i - 1 >= 28 ? i : null;
}
```

This tells you when the views stopped. It doesn't tell you why.

## The mistake I made

My oldest videos seemed to start five years ago, and I blamed YouTube for it. It was me. My own code asked for the last 1,860 days and nothing else.

The clue was on another screen of the same app: a daily report for the whole channel that goes back to 2007.

Before you write "the API only gives you X", look at the start date you are sending.

## Two details for the chart

- **Draw weeks, not days.** Over two years, daily points are just noise.
- **Make every week end today.** If your last week has three days in it, the line dives at the end and it looks like bad news.

*Posonty. I build my own apps with AI and write about what breaks.*
