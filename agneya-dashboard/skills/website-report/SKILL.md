---
name: website-report
description: In-depth report of one website from the Agneya dashboard. Use when the user asks how one website is doing, why its revenue moved, or for its pages, ad units, hours, countries or UTM values. Reads only, changes nothing.
---

# Website report

Look at one website from several sides and say what got better or worse. This skill only reads.

## Steps

1. Find the website. If the user did not name one, call `get_overview` and ask which of their websites they mean.
2. Pick the period: the last 7 full days unless the user says otherwise. Never more than 92 days in one call. Leave today out, or say it is not complete.
3. Call `report_dashboard` for the period and the website: revenue, sources, ROI and the main metrics per day.
4. Call `report_compare_periods` for the period against the same number of days just before it. This shows what changed.
5. Call `report_ad_units` with `by` = `ad_unit`, then with `by` = `page`. For the one ad unit or page that moved most, call it again with `value` set to it: this adds its days and countries.
6. Call `report_key_values` for the keys the question is about: country, UTM source or campaign, landing page, placement.
7. For a question about the time of day, call `report_hourly` for one day, with `split` = `ad_unit` if needed.
8. For a question about fill, call `report_ad_requests`: requests, answered, filled, shown.

## How to write the report

- Start with two lines: what the website earned in the period and how that compares with the period before.
- Then "What got better" and "What got worse", each with at most three points, each point with its numbers.
- Then the tables the user asked about. At most 10 rows each; say how many rows were left out.
- These reports come from the websites' own tracking, in US dollars. Say so once. Do not add Ad Manager earnings to them.
- A value that is null is not known.
- If a floor looks too high or too low, say what you see and offer the price-rules skill. Do not plan a change from this skill.
