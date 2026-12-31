# My app said 32 searches left. YouTube said zero.

December 31, 2026 · Posonty

My app counts how many YouTube searches I have left today. One day it said 32. I pressed search, and YouTube answered that I had none.

The count was right. The clock was wrong.

## Setup

| Parameter | Value |
| --- | --- |
| API | YouTube Data API v3, `search.list` |
| Daily limit | [100 searches a day by default](https://developers.google.com/youtube/v3/determine_quota_cost) |
| When it resets | Midnight Pacific Time |
| Where I am | Spain, usually 9 hours ahead |
| My counter | One record per day, in my own database |

## What went wrong

My counter started a new day at midnight in Spain. YouTube starts it at midnight Pacific Time, which is 9:00 in the morning for me.

So for nine hours every day, my app thought the searches were fresh and YouTube was still counting yesterday.

Then I fixed the time zone and made it worse for a while: the searches already used that day were saved under a different date, so the new counter couldn't see them.

## The fix

Name the day the way the provider does:

```js
const quotaDay = () =>
  new Intl.DateTimeFormat('en-CA', {
    timeZone: 'America/Los_Angeles',
    year: 'numeric', month: '2-digit', day: '2-digit',
  }).format(new Date()); // "2026-12-31"
```

Use the time zone name, not "minus 9 hours". Spain and California don't change their clocks on the same weekend, so for a few weeks a year the difference is 8 hours.

And when the provider says there is nothing left, believe the provider:

```js
// Simplified from the real code
async function search(query) {
  const day = quotaDay();

  try {
    const result = await youtubeSearch(query);
    await addOne(day);
    return result;
  } catch (e) {
    if (isQuotaError(e)) await setLeft(day, 0); // YouTube wins over my own count
    throw e;
  }
}
```

## What I'd do from day one

- **Copy the provider's clock**, not yours and not your server's.
- **Treat your counter as a guess.** The real count lives on the other side.
- **Show the reset time in local time.** "More searches at 9:00" is more useful than "quota exceeded".
- **Careful when you change the date key.** What was saved under the old one doesn't move by itself.

*Posonty. I build my own apps with AI and write about what breaks.*
