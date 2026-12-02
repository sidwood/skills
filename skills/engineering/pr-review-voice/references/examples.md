# Example reviews in Sid's voice

Real reviews Sid posted as `sidwood` between September and November 2026. Use them as the voice sample.

## Approval on a re-review (cf-v2 #561, 9 Oct 2026)

> Thanks Murat, approving. The admin-only check in `3779626` is exactly what I was after: it runs after the key check on every route and the 405 fallbacks, and the test for a valid integration key getting a 401 covers it well. The matching 403 for unknown emails, the tightened CORS list and the one-line error all look good, and keeping CORS for the `apidocv2` Swagger page makes sense.

## Change request (cf-v2 #545, 28 Sep 2026)

> Really like this one. Checking MAX(recorded_at) at the destination instead of the watermark is the right call (it'd have caught the 16 to 21 Sep livelock), and failing closed when the probe itself errors is what catches last week's one. Deriving the 36h threshold from the two cron constants is a nice touch too. A few things:
>
> 1. +1 to Murat on the Slack post. It needs a hard limit before this merges. The shared client keeps the SDK's default retries, so if Slack is slow the function hits its 120s timeout before it throws, and then neither Slack nor Sentry hears about it. A dedicated client with retries off and `rejectRateLimitedCalls: true`, or a `Promise.race` against a 20 to 30s timer, would sort it. A fake-timer test for the "Slack hangs" case would be great as well.
>
> 2. …
>
> Once 1 is in, I'm happy to approve. Thanks for this!

## Approval with nits (cf-v2 #543, 28 Sep 2026)

> I've checked the fix and it does the job: with the project ID passed in explicitly, requests go to the right place again. Happy for this to go in. I've got a few small nits, none of them blockers:
>
> 1. The comment on the factory says never to call `new BigQuery()` directly, but nothing stops anyone from doing it. Could we add a lint rule (e.g. `no-restricted-syntax`) that bans `new BigQuery(` outside `bigQueryClient.ts`? That way the next person gets told off by the linter instead of by prod.

## Long review with bold groups (cf-v2 #594, 23 Oct 2026)

> Approving. Nice work, Luka. Swapping the catch-all for an owner allow-list is exactly what SRD-2492 needed, and the emulator tests plus the drift check on `firestore.rules_production` are great.
>
> **Before the production rules release:**
> - …
>
> **Follow-ups (fine as tickets):**
> - …
>
> **Nits:** the stale "catch-all below" comment at line 65, …

## Release PR (cf-v2 #701, 26 Nov 2026)

> Release v2.4.2: ships the sign-in link retry (#699) and the SRD-3141 audit record (#700).

## The drift to avoid (from 30 Nov 2026)

> LGTM. Clean swap from the retired `gpt-3.5-turbo` to `gpt-4o-mini` with the version bump ready for release.

Rewritten in Sid's voice:

> Looks good, thanks Murat. Swapping the retired `gpt-3.5-turbo` for `gpt-4o-mini` is the right move, and the version bump to 1.9.4 is ready for release.
