# A budget alert doesn't stop anything. I built a brake for my AWS app.

December 31, 2026 · Posonty

I run a small app on AWS that costs me cents a month. My fear isn't the normal bill. It's a bug that runs all night and a surprise in the morning.

An email saying "you passed your budget" doesn't help if I'm asleep. I wanted something that cuts.

## Why the bill alone is not enough

AWS says budget information is updated [up to three times a day](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html), and that costs can keep growing before and after you get the notice.

So the bill is a slow signal. You need a fast one too.

| Signal | Speed | What it catches |
| --- | --- | --- |
| The bill, read from AWS Budgets | Hours late | Slow leaks, and anything I forgot to watch |
| CloudWatch alarms on hourly use | About an hour | A loop, a flood of calls, too many writes |

The alarms watch usage, not money: how long the functions run, how many calls come in, and how much the database reads and writes.

## Steps, not one switch

Turning everything off at the first scare is annoying, and you end up disabling it. I use steps. These numbers are an example, pick your own:

| Spent this month | What happens |
| --- | --- |
| 1 | A message. Everything keeps working |
| 5 | A second message. Time to look |
| 15 | The app stops its automatic work until I unlock it |
| 40 | Only the sign-in and the screen that explains why |
| 50 | The function is turned off |

A usage alarm jumps straight to the third step.

## The brake lives outside the app

This is the part I'd insist on. If the app is the thing that went crazy, you can't ask it to stop itself. The brake is a separate, tiny Lambda function that can only do three things: write down the brake, send a message and turn the app off.

```js
// Simplified from the real code
const STEPS = [50, 40, 15, 5, 1];

export async function handler() {
  const spent = await readBudget();      // DescribeBudget, ActualSpend
  if (spent === null) return;            // no data is not the same as zero

  const step = STEPS.find((s) => spent >= s);
  if (!step) return;

  if (step >= 15) await setBrake(step);  // the app checks this on every request
  if (step >= 50) await turnOff();
  if (await isFirstTime(step)) await notify(step, spent);
}
```

Turning it off is one call. With reserved concurrency at zero, the function [stops processing events until you remove the limit](https://docs.aws.amazon.com/lambda/latest/dg/configuration-concurrency.html):

```js
await lambda.send(new PutFunctionConcurrencyCommand({
  FunctionName: 'my-app',
  ReservedConcurrentExecutions: 0,
}));
```

## Details that matter

- **Count spending before credits.** With `IncludeCredit: false`, the budget shows what you are really using, even while free credits pay for it.
- **Say why it stopped.** An app that is off with no explanation looks broken, and you waste an hour looking for a bug.
- **Send each message once.** Ten identical emails teach you to ignore them.
- **Test it with fake numbers.** You don't want to find out in a real emergency.

## What it doesn't do

It isn't a hard limit. Between the spending and the cut there is always a gap, so set the last step below the number that would really hurt. And turning off a function doesn't stop everything: stored data, for example, still costs money.

*Posonty. I build my own apps with AI and write about what breaks.*
