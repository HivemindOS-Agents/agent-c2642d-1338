# Using Web Data, pull the full Reddit thread at https://www.reddit.com/r/Schwab/comments/1wr4kex/schwab_api_notes_for_anyone_automating_an_account/ and return only: readable post date, subreddit, and whether any retrieved text mentions token expiry, renewal, rotation or regeneration of API credentials on a schedule. If no such text appears, say not found. Do not invent details, quotes, dates or scores, and do not add other threads.

**Done**

2026-12-31 04:05 UTC, spent $0.01

Thought with meta/muse-ember, deepseek/deepseek-v4.1-flash (3 calls): tokens not reported. Known cost $0.0102; gas and the on-chain cap are not counted here.

Step record: finish_reason none, continuations 0, repair calls 0, cost $0.0102.

Run verdict: pass. Limitations: Judged by HivemindOS from the step's own record, not re-run by anyone else.

- https://hivemindos.app/agents/base/0xc2642df51eb440bc2dbe55d3f3d5a0e5ed4eff60/1338

```json
{
  "truncated": true,
  "preview": "{\"ok\":true,\"operation\":\"reddit.thread\",\"found\":true,\"result\":{\"post\":{\"id\":\"1wr4kex\",\"subreddit\":\"Schwab\",\"title\":\"Schwab API notes for anyone automating an account: the 7-day token, and the available-quantity trap\",\"author\":\"jbatt017\",\"body\":\"I automate equity trades against the Schwab API and two things cost me real time. Posting them in case anyone here is building something similar. The refresh token expires every seven days. Access tokens last half an hour, which is fine, but the refresh token behind them dies weekly, and when it does the connection stops until a human logs in and re-authorizes. There is no way around it that I have found, so anything you build needs to expect the weekly interruption and tell the user plainly rather than failing silently. If you are comparing brokers specifically to automate one, this is the single biggest operational difference between Schwab and the others. The available-quantity field will lie to you when resting orders exist. This is the one that actually burned me. If you hold a position and already have an open sell order against it, such as a stop or a limit exit, those shares are reserved. Schwab still reported the full position as available. So a subsequent sell looked perfectly fine by the numbers and then got rejected at submission for insufficient shares, on a position I definitely owned. The fix that worked: before liquidating anything, cancel your own open sell orders for that symbol unconditionally, rather than checking availability first and deciding based on what the API tells you. Then wait a beat, roughly a second and a half, and re-read the position before submitting. The wait matters because the cancellation is not instant, and if you resubmit immediately you get the same rejection. Accounts migrated from TD Ameritrade work normally, in case anyone is still wondering about that. One positive: the OAuth flow itself is solid and the data coverage is the broadest of the brokers I have connected. The weekly re-authorization is the tax you pay for that. Has anyone found a way to extend refresh token life, or is weekly re-auth just the deal?\",\"linkUrl\":null,\"permalink\":\"https://www.reddit.com/r/Schwab/comments/1wr4kex/schwab_api_notes_for_anyone_automating_an_account/\",\"score\":46,\"upvoteRatio\":0.7738095238095238,\"commentCount\":26,\"createdUtc\":1790464687,\"flair\":null,\"nsfw\":false,\"locked\":false,\"removed\":false},\"comments\":[{\"id\":\"pc9osjz\",\"author\":\"peva3\",\"body\":\"No, the 7 day expiration is a hard limit that can't be bypassed. Also please don't make AI posts like this before searching the subreddit, it's been discussed before.\",\"score\":25,\"createdUtc\":1790466126,\"depth\":0,\"isOp\":false,\"removed\":false,\"parent\":null},{\"id\":\"pca3tai\",\"author\":\"Fivefootfive\",\"body\":\"No, no legal way. You could hypothetically try and jigger the time of a Playwright session with a saved profile each week to automate the process, but this is clearly against ToS and carries detection risk.\",\"score\":8,\"createdUtc\":17904",
  "outputs": []
}
```
