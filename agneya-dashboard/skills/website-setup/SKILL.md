---
name: website-setup
description: Set up or change a website in the Agneya dashboard. Use when the user asks to add a new website, copy a website, add or remove ad units, add or change a conversion tag (Google Analytics, Google Ads, Meta, TikTok, Tag Manager and others), or change script settings. Changes are planned first and applied only after the user's yes.
---

# Website setup

Work step by step. Each step is its own plan, shown to the user and applied only after their yes.

## Look first

Call `get_website` for the website: name, time zone, network code, script address, runtime, ad units, tags with their position, stored script settings and custom domain. Write keys of tags are shown by their last 4 characters only.

## A new website

1. Ask for the domain, the Ad Manager network code (digits only), a name, the time zone, and the names of the ad units exactly as they are in Ad Manager. Only the owner and admins can add a website.
2. Call `plan_website` with the action create. Show the plan. The ad units must already exist in Ad Manager under those names: the dashboard does not create them there.
3. After applying, nothing is live until the website puts its script on its pages. The script address is in `get_website` and in the dashboard under Websites.
4. Then add the tags, and then the ad blocks with the ad-inventory skill.

## A copy of a website

Call `plan_website` with the action duplicate, the website to copy, the new domain and, if wanted, new names for the ad units. Read these warnings to the user before they say yes:
- The conversion tags are copied too and would count for the same ad and analytics accounts.
- Blocks of the copy are live as soon as the new website loads its script.
- The H5 switch and popup addresses are not copied.
A created or copied website cannot be removed through Claude.

## Ad units

- Add: names as they are in Ad Manager, with letters, numbers, dot, hyphen and underscore only.
- Remove: refused while an ad block or an active price rule uses the ad unit; the answer names them. Past hourly revenue rows of a removed ad unit lose their link to it.

## Tags

- A wrong tag spoils conversion counting in the ad account. Always show the full tag before and after, and ask the user to compare IDs and event labels with the ad account.
- To change a tag, give its position from the tag list. Without a position a new tag is added and the others stay as they are.
- Types and what they need: ga an ID that starts with G-, aw an ID that starts with AW-, gtm an ID that starts with GTM-, fb a pixel ID of digits, tt a pixel ID, rudder a write key and a data plane address, messenger a custom endpoint, cdp a write key.
- Events have a label and an action (page impression, page scroll, link click, ad request, ad response, ad view, session start, escalated measurement, paid session start, returning session start), and optionally a debounce time.
- To keep a stored write key, give it back exactly as it was shown. This works only while the other fields of the tag (such as its address) stay the same; to change them, the user gives the key in full.
- A gtm, rudder or messenger tag loads outside code on every visitor's page or sends visitor data to an address of choice. Only the owner can add or change one, and only with "Allow code changes" switched on in Settings → Claude.

## Script settings

- Texts such as the ad label are plain text: no angle brackets, quotes, backslash or ampersand. For an apostrophe use the curved one.
- Change only the parts the user names: theme (ad label, primary colour), loader, style overwrite, telemetry, extra info, and price rule settings (key, mode, list of floor values).
- Removing a floor value that active price rules use is refused; the answer names the rules.
- The price rule key and mode decide how every floor of the website reaches Ad Manager. Warn before changing them.
- Snippets and modifiers are code. Only the owner can change them, and only with "Allow code changes" switched on in Settings → Claude. Show the full text.
- The H5 switch changes the script runtime of the whole website. Warn clearly.

## Not through Claude

- Custom domains are connected, verified and removed in the dashboard, because that step issues a certificate on the server.
- Deleting a website, changing its domain or its network code.

## Making a change

1. Call `plan_website`. Nothing changes yet.
2. Show the user `would_change` line by line and every warning, exactly.
3. Apply only after the user says yes in the chat: call `apply_change` with the plan ID and the confirm code of that plan.
4. Give the change number. Most changes can be taken back with `undo_change`.
