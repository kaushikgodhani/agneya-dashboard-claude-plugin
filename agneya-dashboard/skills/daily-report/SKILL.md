---
name: daily-report
description: Daily report from the Agneya dashboard. Use when the user asks how yesterday or today went, for a daily summary, or for revenue, spend, profit and ROI per website. Reads only, changes nothing.
---

# Daily report

Give the user a short report of one full day. This skill only reads.

## Steps

1. Call `get_overview`. Note the user's role, their websites, today's date in India, the rupee rate and whether GST is added to spend.
2. Pick the day. Use yesterday (India time) unless the user names a day. Today is not complete: if the user asks for today, say the numbers are so far and still moving.
3. Call `report_dashboard` with `start_date` = the day before and `end_date` = the day. It gives revenue, sources, cost, ROI and the main metrics per website and per day, from the websites' own tracking.
4. If the user is the owner or an admin, call `report_campaigns` for the day with `compare_previous` = true. It gives Google Ads spend against Ad Manager earnings, profit and ROI per website. Members cannot use this report: leave it out for them and say so in one line.
5. Call `report_ranking` for the day with `by` = `website` to see which websites earned most and least.

## How to write the report

- One line first: revenue of the day and the change from the day before. For the owner and admins also spend, profit and ROI.
- Then a small table per website: revenue, sessions or impressions, eCPM, and for managers spend, profit and ROI. Show a loss clearly.
- Then "Three things to look at": the biggest falls or rises, a website whose page match rate or eCPM moved a lot, a campaign group that lost money. Use only what the numbers show.
- Never add tracking earnings and Ad Manager earnings together. Say which one each number is.
- Repeat the money line the tool gives: the rupee rate and whether GST is in the spend.
- A value that is null is not known. Do not write it as zero.
- Keep it short. Give no advice unless the user asks. For a deeper look at one website use the website-report skill; for campaigns the campaign-review skill.
