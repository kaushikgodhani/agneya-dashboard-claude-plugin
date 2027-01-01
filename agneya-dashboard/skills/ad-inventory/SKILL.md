---
name: ad-inventory
description: Read and change ad blocks and popups of a website in the Agneya dashboard. Use when the user asks to create, change, copy, publish, delete or undo an ad block, to show a block only in some countries or on some pages, to make a quiz popup, or to set a popup's address, steps, colours or texts. Changes are planned first and applied only after the user's yes.
---

# Ad inventory and popups

An ad block puts one ad unit on a website. Types: interstitial, offerwall, cow, anchor, static-content, fixed, rewarded. A popup is a cow or offerwall block with an address.

## Look first

1. Call `get_ad_blocks` for the website. For one block in full, give its ID. Note which blocks are on the website, which have unpublished edits, and which share a placement.
2. For popups call `get_popups`. It says whether each address is online and, if not, why.

## The right field

- "Only in these countries": set `countries`, for example US and CA. One value with an exclamation mark in front means everywhere except that country. An empty list means everywhere. The United Kingdom is GB, never UK.
- "Only on these pages": set `pages`, for example the path of the page. One value with an exclamation mark in front means not on that page.
- "Only for this UTM source": not possible for a block. The website script does not get it. Say so, and offer a price rule by utm_source or utm_campaign if a different floor for those visitors would help.
- A fixed floor on a block beats every price rule for it. Warn the user.
- Blocks that share a placement are used in the order of their numbers: the first one that fits the page, country and device wins. Say this when a new block or a copy shares a placement.
- Labels, cookies and the texts and values in the options of a block are plain text: no angle brackets, quotes, backslash or ampersand. For an apostrophe use the curved one. An option that holds an address takes a plain https address only. The steps of a popup (questions, answers, button) can hold any text.
- A copy or an undo that would bring fallback HTML back onto the website follows the same rule as fallback HTML itself.
- Fallback HTML is code. Only the owner can change it, and only with "Allow code changes" switched on in Settings → Claude.

## A quiz popup in one plan

A quiz popup is a cow block whose steps are questions with answers, a loading screen, and a last screen with a headline and a button. Make it complete with one `plan_ad_blocks` call: action create, type cow, the ad unit, a name, the pages and countries in the settings, and with them the steps, the address and publish set to true. The plan shows the steps, the address and the options line by line.

- With steps and an address the block shows its quiz on its own pages: the website gets the quiz from the popup address. Nothing has to be changed on the pages of the website.
- Without an address the website cannot get the steps. Always give both.
- A new cow block has a close button.
- If a live block already uses the same placement, the plan warns about it: the new quiz shows only where that block does not fit. Plan the change of that block too, for example everywhere except the country of the quiz. Show all plans together, and after the yes apply the quiz first and the other block last.
- When the address of such a block changes, its quiz follows the new address. When the address is removed, its popup stops showing: the plan warns.

## What happens when

- A new block is not on the website until it is published. Create it with all its settings, show it to the user, then publish when they say so.
- A change to a published block is saved and published together, so the website shows it at once. Keep it as a draft only when the user asks for that. A block with a popup address cannot be saved as a draft: the address would go offline.
- A copy has all settings of the original and is not published. It has the same placement as the original, so change its countries, pages or device before publishing.
- Publish and discard always name the blocks by number, never "all".
- A block with unpublished edits made in the dashboard by somebody else: the plan shows those edits. Read them to the user before publishing.
- A popup address answers only while its block is published and active. Changing or removing an address breaks pages that already use it: always name the old address in your warning. Changes show within 2 minutes.
- Popup content: the steps in order (question with answers, loading, and last a callToAction with its headline and button), colours as hex values, offerwall texts, and the layout of a cow popup (interactive or loader). Send all steps, not only the changed one.

## Making a change

1. Call `plan_ad_blocks` or `plan_popup`. Nothing changes yet.
2. Show the user `would_change` line by line and every warning, exactly. Say when it goes live.
3. Ask for a clear yes. Apply only after the user says yes in the chat: call `apply_change` with the plan ID and the confirm code of that plan.
4. Read the answer: it says whether the website script still builds and, for a popup, whether the address answers. Tell the user.
5. Give the change number. To take it back, call `undo_change` with that number: it makes a plan too, which is shown and confirmed the same way. A deleted block comes back with a new number.

## Rules

- Never plan a change the user did not ask for. Never apply a plan the user has not seen.
- One plan holds at most 25 blocks by default.
