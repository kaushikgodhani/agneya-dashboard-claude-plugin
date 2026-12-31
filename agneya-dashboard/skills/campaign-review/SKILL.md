---
name: campaign-review
description: Review of Google Ads campaigns in the Agneya dashboard. Use when the user asks which campaigns lose or make money, about ROI of campaigns, or what to do about a campaign. For the owner and admins. Suggests only; campaigns cannot be changed through Claude.
---

# Campaign review

Find the campaigns that lose and the ones that win over full days, and suggest what to look at. Nothing is changed: campaigns can only be edited in the dashboard or in Google Ads.

## Steps

1. Call `get_overview`. The campaign reports are for the owner and admins. If the user is a member or viewer, say so and stop.
2. Pick the period: the last 7 full days unless the user says otherwise. Leave today out.
3. Call `report_campaigns` for the period with `compare_previous` = true. It gives spend, Ad Manager earnings, profit and ROI per website.
4. For each website that matters (the biggest losses and the biggest profits), call `report_campaigns` again with `website` set: this gives its campaigns.
5. For a campaign worth a closer look, call `report_campaign_breakdown` with its ID and `by` = `hour`, `country` or `device`.
6. Call `report_account_balances` if the question is about budgets running out.
7. The owner can also call `report_copilot` with `view` = `advice` to see the dashboard's own advice per campaign.

## How to judge

- Spend is in rupees, with 18% GST added unless the owner switched that off. Earnings are Ad Manager earnings in US dollars, turned into rupees at the rate in Settings → Claude. Repeat the money line of the tool.
- Profit = earnings − spend. ROI = profit ÷ spend, worked out from the sums.
- Ad Manager earnings arrive a few hours late. A campaign that started in the last day may look worse than it is: say so instead of calling it a loss.
- A campaign with spend but earnings that are null or zero may have a tracking problem (UTM) and not a real loss. Say "earnings missing, check the tracking".
- Small numbers prove little. Do not judge a campaign on a few clicks.

## How to write the review

- "Losing": at most 10 campaigns, sorted by loss, each with spend, earnings, profit, ROI and one line on where it loses (hour, country or device) if you looked.
- "Winning": at most 5, the same way.
- For each losing campaign one suggestion to consider: lower the budget, leave out a country or hours, check the tracking, or pause. Say clearly that these are suggestions and that the change is made in the dashboard or in Google Ads, not through Claude.
