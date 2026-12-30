---
name: post-performance-review
description: Explains why a social post did well or badly by comparing it with the account's own median and middle range for the same format and age, checking where views came from, separating hook, topic, format, timing and paid effects, and turning the finding into one test. Use when someone asks "why did my post flop", "why did my reach drop", "why did this go viral", "low views on reels", "best time to post for my account", "am I shadowbanned", or shares post analytics and wants an explanation.
license: MIT
---

# Post Performance Review: Why a Post Flopped

"Why did this post do badly?" usually gets answered with a shrug at the algorithm. There is often a clearer answer in the account's own data: the post was a different format, the opening lost people early, it went out at an odd time, or it was simply a normal result that looked low next to last week's outlier. This skill compares fairly, then turns the finding into a test.

## Get the data

Ask for exports or screenshots that cover:

- The post in question: format, publish date and time, caption, the asset, any paid boost.
- At least 15 to 30 recent posts from the same account and platform, with the same metrics, so there is a baseline. Fewer is possible but say the conclusion is weak.
- Per-post metrics the platform gives: reach or views, view sources (followers versus non-followers, feed, search, profile, shares), engagements by type, saves, shares, link clicks, and for video the average watch time and the retention curve if available.
- Anything unusual that day: news, an outage, a holiday, a collaboration, a mention by a large account.

## Compare like with like

Build a baseline for each format separately. A text post and a short video on the same account can have very different normal ranges.

Compare posts at the same age. A post published yesterday cannot be judged against posts that have had a month to collect views. Use a fixed window, such as the first seven days, if the platform shows results over time; otherwise wait until the new post is as old as the window you use, or note the gap.

```text
Account baseline, short video, last 20 posts (hypothetical)
Views:      median 1,800   middle half 1,100 to 2,900
Saves:      median 22
Avg watch:  median 7.5 s

Post in question: 900 views, 9 saves, 4.1 s average watch
```

In a spreadsheet, with the baseline posts' views in B2:B21, the median is `=MEDIAN(B2:B21)` and the middle half runs from `=QUARTILE(B2:B21,1)` to `=QUARTILE(B2:B21,3)`. Leave the post in question out of its own baseline, and leave out boosted posts unless every post was boosted.

Use the median and the middle half (25th to 75th percentile) rather than the average. If the post sits inside the middle half, it was a normal post. Tell the user that plainly; it saves them from fixing what is not broken. If it sits outside, look for why. In the example, 900 views is half the median and below the bottom of the middle half (1,100), and the average watch of 4.1 s is just over half the usual 7.5 s, so the opening is the first place to look.

## Where the difference came from

Work through these in order. Stop when the evidence points somewhere.

1. **Distribution source.** Did the post reach fewer non-followers than usual? Was the drop in feed, search or shares? A post that followers liked but nobody shared usually stays small.
2. **The opening.** For video, check how many viewers dropped in the first seconds compared with the baseline. A steep early drop points at the hook or first frame. For carousels, check whether people swiped past the first slide, if reported. For text, the ratio of expands or clicks to views.
3. **Format.** Was it a format the account rarely uses? New formats often need several tries.
4. **Topic and pillar.** Compare with other posts in the same pillar. Some topics simply interest fewer people; that is useful, not a failure.
5. **Timing.** Compare with posts at similar times and days. Look at the account's own audience activity data if the platform shows it, rather than a generic "best time to post" list.
6. **Paid and outside effects.** A boost, a collaboration, a press mention or a trend can inflate results. Remove those from the baseline or mark them.
7. **Platform changes.** If many posts dropped at once, from a specific date, the cause may be a platform change or a metric definition change. Check the platform's announcements and look at whether peers report the same.

## For a post that did well

Use the same steps to find why, then ask: can the cause be repeated? A post that took off because a large account shared it may not be repeatable. A post that did well because of a specific hook pattern or topic is.

## Turn it into a test

End with one test, not a list of ten tips.

```text
Finding: short videos that open with the result hold viewers longer than ones that open with a person talking (6 of 8 posts, hypothetical)
Test: next 6 short videos open on the result; keep topic mix and posting times the same
Measure: share of viewers still watching after the first few seconds, average watch time
Review on: date, after all 6 are out
```

Decide before the test how you will read it. A fair rule for small accounts: call it a likely win only if most of the test posts (say 5 of 6) beat the baseline median on the measured metric, and treat anything less as no clear answer. Six posts cannot prove a cause; they can show a direction worth keeping. Eight posts in the finding above is also a small sample, which is why the next step is a test and not a rule.

Keep everything else steady so the test means something. If the user also wants a best posting time, design a simple rotation over several weeks and compare medians by time slot, with enough posts per slot to be worth reading.

## Words to use carefully

- Avoid "shadowban" unless the platform confirms a restriction on the account. Check the account status or support pages the platform offers, and whether the account received a warning.
- Do not claim to know how a ranking system works beyond what the platform has published.
- Do not promise that changes will raise reach. Say what the test will tell the user.

## Output

A short note: the post against baseline, the most likely cause with evidence, what was ruled out, and the test. The agent reads data the user shares; it does not change, delete or repost anything on the account without the user's OK.
