---
name: best-times
description: Find the best time to post from the user's own TimeToPost history and schedule into it. Use when the user asks "when should I post", "what is my best time on Instagram", "when do my posts do best", "move this to a better time" or "plan my week around my best times".
---

# Best times to post

## Steps

1. **`whoami`.** Confirm the workspace is the one the user means. Stop if it is not.
2. **`get_optimal_times`**, with `platform` (for example `instagram`, `tiktok`, `twitter`, `linkedin`) when the user asks about one network. Without it you get one answer across all networks.
3. **Read the result** from `recommendation`:
   - `bestHours`: up to 5 `{hour, score, postCount}`.
   - `bestDays`: up to 3 `{dayOfWeek, dayName, score, postCount}`. `dayOfWeek` 0 is Sunday.
   - `bestTimeSlots`: day and hour pairs with a `confidence` of high, medium or low.
   - `dataPoints` and `message`: how much history is behind it.
4. **Convert from UTC.** All hours and days are UTC. Ask for the user's time zone if you do not know it, convert, and say which zone you are showing. A late UTC hour can fall on the next or previous day locally.
5. **Say how solid it is.** Quote `dataPoints`. Scores are relative numbers, so compare them with each other and never present them as percentages or promised results.

## When there is no personal data

- Empty lists: fewer than 3 measured posts. Say so.
- X with fewer than 10 measured posts returns research defaults: `postCount` 0 and low confidence. Call them general defaults, not the user's data.
- A 403 means the plan does not include best times. Tell the user.
- In all three cases `best_time_teaser` (hosted server only; `platform` is one of instagram, tiktok, twitter, linkedin, pinterest, youtube, facebook) gives a public curve by UTC hour. Label it as general guidance and report the source it returns.

The history is per workspace and per network. It is not split by individual account.

## Scheduling into a slot

Only when the user asks. Pick a future date for the slot and write it as ISO 8601 with `Z`.

- New content for review: `create_drafts` with `schedule_hint` set to that time, or `"optimal"`.
- Existing draft or scheduled post: `update_post` with `postId` and `scheduledAt`. This makes it go live at that time, so confirm the post, the accounts and the local time first.
- New post straight to the queue: `schedule_post` with `scheduledAt`, after the same confirmation.
