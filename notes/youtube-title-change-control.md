# More views after a new title? That doesn't mean the title worked.

December 31, 2026 · Posonty

I changed the title of an old YouTube video and wanted my app to tell me if it helped. The obvious version is "views before" against "views after". I nearly shipped that, and it would have lied to me.

If the whole channel goes up that month, every new title looks like a genius idea.

## What you need to compare

Two things move at the same time: your video, and everything else. So measure both.

| Piece | What I use |
| --- | --- |
| Before | Average week over the 28 days before the first change |
| After | Average week over the last 28 days, counted from the last change |
| The day of the change | Not counted on either side |
| Control | My other videos that were already old when the window starts |
| Left out of the control | Videos with a new title, videos I made public again, and new uploads |
| Wait | 14 days before giving any verdict |
| Backend | YouTube Analytics API, Node.js on AWS Lambda |

The control group is the important part. Those videos got no changes, so they show what the channel did on its own.

## The code

One request gives you daily views for a whole batch of videos added together. The `video` filter takes [up to 500 IDs](https://developers.google.com/youtube/analytics/dimensions). I send 200 at a time and add up the days.

```js
// Simplified from the real code
async function controlViews(ids, startDate, endDate) {
  const perDay = {};

  for (let i = 0; i < ids.length; i += 200) {
    const rows = await analytics({
      startDate, endDate,
      metrics: 'views',
      dimensions: 'day',
      filters: 'video==' + ids.slice(i, i + 200).join(','),
      sort: 'day',
    });
    for (const r of rows) perDay[r.day] = (perDay[r.day] || 0) + Number(r.views);
  }

  return perDay;
}
```

Then measure your video and the control over exactly the same days:

```js
// a and b are weekly averages: before and after
const change = (a, b) => Math.round((b / a - 1) * 100);

function verdict(video, control) {
  const mine = change(video.before, video.after);
  const others = change(control.before, control.after);

  if (mine >= 20) return mine - others >= 15 ? 'Up more than the rest' : 'Up, but so is everything else';
  if (mine <= -20) return others - mine >= 15 ? 'Down more than the rest' : 'Down, but so is everything else';
  return 'About the same';
}
```

## What it looks like

These are made-up numbers:

| Your video | Your other old videos | What you can say |
| --- | --- | --- |
| +137% | +4% | Up more than the rest |
| +95% | +90% | Up, but so is everything else |
| -33% | -30% | Down, but so is everything else |

The second row is the trap. On its own, +95% looks like a win.

## What this still can't tell you

- **It isn't proof.** It's a much better clue. For proof you would need to split the audience at random.
- **Bad weeks end by themselves.** If you only change titles when a video is at its worst, some will recover without your help.
- **Small numbers jump around.** Going from 5 to 10 views is +100% and means nothing. I also ask for a difference of at least 10 views a week.
- **The last days are missing.** Google says processing [usually takes 48 to 72 hours](https://developers.google.com/youtube/analytics/data_model). Don't read those days as a drop.

The thresholds (20%, 15 points, 14 days) are my choice, not a standard. Change them to fit your channel.

*Posonty. I build my own apps with AI and write about what breaks.*
