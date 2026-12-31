# The AI wasn't answering, and my app didn't tell me

December 31, 2026 · Posonty

I type a product and my app asks an AI for four kinds of people who might need it. For a while, the four answers were always generic. A drone and an air fryer got almost the same ones.

It looked like a bad prompt. In fact, the prompt never got an answer: the AI service was returning `503`, and my app was filling the gap with a template.

## Setup

| Parameter | Value |
| --- | --- |
| API | Gemini API, `generateContent` |
| Output | JSON with a schema |
| Error | `503`, model overloaded |
| Before | 2 models, 1 try each |
| After | 3 models, up to 6 tries, 20 seconds in total |
| Backend | Node.js on AWS Lambda |

## What went wrong

1. **It gave up too soon.** Two quick tries, and that was it.
2. **The backup looked like a real answer.** The template was there so the screen wouldn't be empty. Nothing on the screen said it was a template.
3. **It charged for the failure.** I keep my own daily limit of AI calls, and the failed ones were being counted.

The second one is the worst. An error on the screen sends you to the logs. A weak answer sends you to rewrite the prompt.

## The fix

Try several models, start the next one if the current one is slow, and keep the first good answer.

```js
// Simplified from the real code
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));

async function firstAnswer(models, ask, { budget = 20000, patience = 7000, pause = 700 } = {}) {
  const end = Date.now() + budget;
  const stop = new AbortController();
  const errors = [];
  const running = [];
  let answer = null;

  for (const model of models) {
    if (answer || end - Date.now() <= pause) break;

    const signal = AbortSignal.any([stop.signal, AbortSignal.timeout(end - Date.now())]);
    const attempt = ask(model, signal)
      .then((data) => { answer ??= { model, data }; })
      .catch((e) => { errors.push(`${model}: ${e.message}`); });
    running.push(attempt);

    // Move on when this one ends, when an older one wins, or when it takes too long
    const older = running.map((p) => p.then(() => answer || new Promise(() => {})));
    await Promise.race([attempt, ...older, sleep(Math.min(patience, end - Date.now()))]);
    if (!answer) await sleep(pause);
  }

  if (!answer) await Promise.race([Promise.all(running), sleep(Math.max(0, end - Date.now()))]);
  if (!answer) errors.push(`no answer in ${budget} ms`);
  stop.abort();
  return { answer, errors };
}
```

I pass the list of three models twice, which gives the six tries. `ask` must throw when the response isn't OK or the JSON is broken, so a bad answer counts as a failure.

Then the part that matters most, telling the truth about the result:

```js
const { answer, errors } = await firstAnswer([...models, ...models], ask);

if (!answer) {
  console.error('ai failed', errors);
  return { source: 'template', charged: false, data: template(product) };
}

await countOne(); // only now
return { source: 'ai', model: answer.model, charged: true, data: answer.data };
```

With `source` in the response, the screen can say it: "The AI is busy. These are general ideas, and this try doesn't count."

## Before you copy it

- **Retry only what can recover.** Google's docs recommend [retrying temporary errors such as 429, 408 and 5xx](https://ai.google.dev/gemini-api/docs/troubleshooting), waiting longer each time. A 400 or 403 won't fix itself.
- **This spends more requests.** Starting a second model while the first is still thinking can use two calls for one answer. That is fine for a person waiting at a screen. For work in the background, use one model and longer waits.
- **My counter is not the provider's.** Not charging a failure on my side doesn't mean the provider didn't count it.

## How to catch it earlier

Make the AI fail on purpose. Point the app at a wrong address, use it as normal, and look at the screen. If you can't tell that the AI is off, your users can't either.

## Did this happen to you?

If your app has a backup answer, open an [issue](https://github.com/posonty/build-notes/issues) and tell me how you show it. Please leave out your API keys.

*Posonty. I build my own apps with AI and write about what breaks.*
