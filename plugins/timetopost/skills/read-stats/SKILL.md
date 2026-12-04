---
name: read-stats
description: Report how the user's posts performed using TimeToPost data. Use when the user asks "how did my posts do", "what worked this week", "stats for this post", "which post got the most views", "did this bring signups" or "compare my accounts".
---

# Read post stats

Read only. Do not change, cancel or schedule anything while reporting.

## Start

`whoami` to confirm the workspace.

## Pick the tool for the question

| Question | Tool |
| --- | --- |
| All-time totals | `get_engagement_summary` (no inputs, no date range) |
| One post or a few posts | `get_post_metrics` with `post_ids` (the first 20 are used) |
| Last 7 or 30 days, views to paid | `reach_summary`, `reach_list_posts`, `reach_get_post`, `reach_hints` (`range`: `7d` or `30d`) |
| Compare by account details, network or test | `get_analytics_by_meta` with `group_by`, optional `metric`, `from`, `to`, `provider`, `test_id` |
| Compare by brand tag | `list_brands`, then `get_engagement_by_tag` |

For a date range without Reach: `list_posts` with `status: "published"` (lowercase), keep the ones whose `publishedAt` falls in the range, then `get_post_metrics` on their ids in groups of 20.

## Report honestly

- `get_engagement_summary` covers all recorded history. Never call it "this week" or "last 30 days". Its `totalPosts` counts measured rows, one per post per account.
- `get_post_metrics` returns one row per account a post went to. Say which account each number belongs to.
- Metrics arrive on a periodic sync. Empty or small numbers on a fresh post mean "not synced yet". Reach marks posts under 48 hours old with `counting: true`.
- A `null` funnel step or a number a network does not share is unknown. Do not report it as zero and do not estimate it.
- `{locked: true}` means the plan has no Reach. Use the date range method above.
- Give the sample size with any "best" or "worst" claim.

## Next step

If the user wants to act on the numbers, `reach_hints` names a post to boost, one not to repost and the weakest account. Suggest the change and wait for a yes before using any tool that writes.
