# My app said the TikTok draft was delivered. It wasn't.

December 31, 2026 · Posonty

I sent a video from my own app to TikTok as a draft. The app said "It's already in your TikTok". The inbox was empty, and the draft never showed up.

Part of this is on TikTok's side. Part of it was my own bug: my code called the draft delivered without any proof.

## Setup

| Parameter | Value |
| --- | --- |
| API | Content Posting API, upload to inbox (draft) |
| App mode | Sandbox, with my account as the target user |
| Scopes | `user.info.basic`, `video.list`, `video.upload` |
| Init | `POST /v2/post/publish/inbox/video/init/` |
| Source | `FILE_UPLOAD` |
| Chunks | One piece up to 32 MB, then 16 MB chunks; the last one takes the remainder |
| Upload | `PUT` to `upload_url` with `Content-Type: video/mp4` and `Content-Range` |
| Status | `POST /v2/post/publish/status/fetch/` with the `publish_id` |
| Polling | Every 3 seconds, 40 tries, about 2 minutes |
| Backend | Node.js on AWS Lambda |

## The bug in my code

My polling loop had one exit for two very different cases: TikTok confirmed the draft, or time ran out. Both ended in the same line, which marked the video as a draft.

```js
// Simplified from the real code
for (let i = 0; i < 40; i++) {
  const s = await fetchStatus(publishId).catch(() => ({})); // errors vanish here
  if (s.status === 'FAILED') throw new Error(s.fail_reason);
  if (s.status === 'SEND_TO_USER_INBOX' || s.status === 'PUBLISH_COMPLETE') break;
  await sleep(3000);
}

await save({ state: 'draft' }); // also runs after 40 tries with no answer
```

Three mistakes in a few lines:

1. A timeout looked exactly like a success.
2. Errors from the status call were swallowed.
3. The last status was never saved, so I can't tell which case mine was.

## The solution

This fixes what your app claims. It does not make TikTok deliver the draft. Save every status, and give the timeout its own name.

```js
async function checkDraft(publishId) {
  let last = null;

  for (let i = 0; i < 40; i++) {
    try {
      last = await fetchStatus(publishId);
    } catch (e) {
      last = { status: 'CHECK_ERROR', error: e.message };
    }

    await saveStatus(publishId, { ...last, checkedAt: new Date().toISOString() });

    if (last.status === 'FAILED') return { state: 'failed', reason: last.fail_reason };
    if (last.status === 'PUBLISH_COMPLETE') return { state: 'published' };
    if (last.status === 'SEND_TO_USER_INBOX') return { state: 'accepted' };

    await sleep(3000);
  }

  return { state: 'unconfirmed', last };
}
```

Then say only what you know:

| State | What the user should read |
| --- | --- |
| `accepted` | TikTok accepted it. Check your inbox before you count on it. |
| `unconfirmed` | Sent, but TikTok hasn't confirmed it. |
| `failed` | TikTok rejected it, with the reason. |
| `published` | It's live. |

Two more things worth adding:

- **A manual way out.** Let the user download the video, copy the caption and post it by hand.
- **No blind retries.** TikTok limits pending drafts, so sending the same video again can make things worse.

## Why `accepted` is not `delivered`

TikTok's docs say `SEND_TO_USER_INBOX` means [the inbox notification was sent](https://developers.tiktok.com/doc/content-posting-api-reference-get-video-status/). In Sandbox, that may not be enough.

Another developer got that exact status for two uploads from a Sandbox app, and [no notification appeared on web or mobile](https://github.com/mategog/mateai-youtube-mcp/pull/44). I haven't found a confirmed cause or an official fix.

## Did this happen to you?

These details would help to narrow it down:

- Sandbox or production
- The last status you got, and when
- Whether the draft ever arrived, and how long it took
- `FILE_UPLOAD` or `PULL_FROM_URL`

Open an [issue](https://github.com/posonty/build-notes/issues). Please leave out your access token, client key and `upload_url`.

*Posonty. I build my own apps with AI and write about what breaks.*
