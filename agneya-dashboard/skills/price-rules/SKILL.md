---
name: price-rules
description: Read and change price rules (floors) of a website in the Agneya dashboard. Use when the user asks to see, set, raise, lower, pause, delete or import price rules or floors, or asks which floor to use. Changes are planned first and applied only after the user's yes.
---

# Price rules

A price rule sets a floor for one ad unit of one website. Active rules are live at once: there is no Publish. A visitor's browser may keep the old script for up to 5 minutes.

## Before proposing a floor

1. Call `get_price_rules` for the website. Note the allowed floor values: a floor must be one of them. Note rules that cover the same case twice.
2. Call `get_ad_blocks` for the website. Note the device of each block and whether a block is limited to certain countries.
3. If the user asks which floor to use, read the numbers first: `report_ad_requests` with the split by floor price, and `report_ad_units` for the ad unit. Propose a floor from the website's own list and say what you expect and what could go wrong (a higher floor can lower the fill).

## How a rule matches

- Empty, a star and an exclamation mark all mean "any".
- The browser takes an exact country before "any", then an exact page before "any", then inside a page utm_campaign, then utm_source, then "any". Other UTM keys never match.
- The device of a rule must be the same as the device set on the ad block. A rule for "any" works only for blocks set to "any", not for mobile blocks.
- A block that is limited to certain countries only uses rules with country "any".
- The United Kingdom is GB. UK never matches.
- Pages are stored as a lower-case path with a slash at the end. UTM values are stored in lower case.
- Of two active rules for the same case only the newer one counts. Do not add a second rule: change the existing one.
- Desired match rate and aggressiveness are only stored. They do not reach the website. Say so if the user wants to change them.

## Making a change

1. Call `plan_price_rules` with the action: create, update, update_many, delete or import_csv. Nothing changes yet.
2. Show the user `would_change` line by line and every warning, exactly. Say when it goes live.
3. Ask for a clear yes. Apply only after the user says yes in the chat: call `apply_change` with the plan ID and the confirm code of that plan.
4. If the answer says somebody changed this in the meantime, make a new plan and show it again.
5. After applying, give the change number and say that it can be undone with `undo_change`. Say when to look again: floors need at least one full day of data, better three.

## Rules

- Never plan a change the user did not ask for. Never apply a plan the user has not seen.
- One plan holds at most 200 rules by default. For more, work in parts.
- Deleting a rule also deletes its history in the dashboard. An undo makes the rule again with a new number.
- A CSV import shows new, changed and skipped lines. Show the skipped lines to the user before applying.
