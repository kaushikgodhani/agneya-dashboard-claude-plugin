# Agneya Dashboard for Claude

Ask Claude about your Agneya dashboard in plain words: what your websites earned, what the campaigns cost, where profit was made or lost, and how price rules, ad blocks, popups and websites are set up. If you allow it, Claude can also change price rules, ad blocks, popups and website settings. It always shows you the exact change first and waits for your yes.

This plugin is for people who have an account on the Agneya dashboard.

## What is inside

- **Connector** to the dashboard: 30 tools that read (10 for the setup, 20 reports) and 6 tools for changes (four make a plan, one applies a plan, one plans an undo).
- **Skills**:
  - daily-report: one full day per website, the change from the day before, and three things to look at.
  - website-report: one website in depth: pages, ad units, hours, countries, UTM values, and what got better or worse.
  - campaign-review: campaigns that lose or win over full days. Suggests, changes nothing.
  - price-rules: reads the numbers first, proposes floors from the website's own list, plans, asks, applies, and says when to look again.
  - ad-inventory: create, change, publish and undo ad blocks and popups, make a quiz popup in one plan, with the right field for countries and pages.
  - website-setup: a new website, ad units, conversion tags and script settings, step by step.

## How to use

1. Connect: Claude opens the sign-in page of the connector. Sign in with your dashboard email and password. On the next page tick "Let Claude make changes" if you want that, and press Allow. Claude never gets your password.
2. Ask, for example: "How did yesterday go?", "Show the price rules of my website", "Show this ad block only in the US and Canada".
3. To end the connection, open Settings → Claude on the connector's page and press Disconnect.

## Changes and limits

- Changes are off until you tick "Let Claude make changes" when connecting. Members and viewers also need the owner's switch in Settings → Claude, and the edit right of that section in the dashboard.
- Every change is a plan first. The plan says line by line what would change, with warnings and when visitors would see it. Nothing changes until you say yes in the chat. A plan is valid for 10 minutes and works once.
- If somebody changed the same thing in the dashboard in the meantime, the plan is refused and a new one is needed.
- Every applied change is written to the dashboard's activity log and can be undone through Claude.
- Limits set by the owner (defaults): 200 price rules in one plan, 25 ad blocks in one plan, 50 changes per person a day (India time).
- Custom code (snippets, modifiers, fallback HTML) can be read. Changing it is off; only the owner can switch it on, for the owner alone. The same switch covers tags that load outside code or send visitor data to a chosen address (Tag Manager, Rudder, Messenger).
- Texts that are shown on the websites (ad label, block labels, option texts) are taken as plain text only.
- Never possible through Claude: deleting a website, changing its domain or network code, members and passwords, Google connections, balances and refunds, and any edit of a campaign. Claude cannot spend money.
- The owner can stop all changes, or Claude completely, with one switch in Settings → Claude.

## Numbers

- Days are calendar days in India time. Today is never complete: compare full days.
- Two kinds of earnings exist and are never added together: tracking earnings (the website reports, nearly live) and Ad Manager earnings (the campaign reports, a few hours behind). Every answer says which one it holds.
- Spend is in rupees. Earnings are in US dollars and are turned into rupees at the rate set in Settings → Claude (90 at first). 18% GST is added to spend unless the owner switches that off. Every answer names the rate and whether GST is in.

## Privacy

The connector reads your dashboard data as you, with your rights, only when Claude calls a tool. It stores the list of connections, the plans and the applied changes. Tokens are stored as hashes only. Write keys of tags are shown by their last 4 characters. Emails of other people are never given to Claude, only names.
