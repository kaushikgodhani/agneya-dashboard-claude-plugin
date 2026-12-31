# Agneya Dashboard plugin for Claude

This marketplace has one plugin, **Agneya Dashboard** (`agneya-dashboard`). It connects Claude to the Agneya dashboard, so people with a dashboard account can ask about the earnings, spend, profit and ROI of their websites and campaigns, and see and change price rules, ad blocks, popups and website settings. Changes are off until allowed; every change is shown as a plan first, made only after a yes, and can be undone. By default at most 200 price rules or 25 ad blocks in one plan and 50 changes per person a day. Claude cannot spend money or edit campaigns. See [agneya-dashboard/README.md](agneya-dashboard/README.md).

## Install

In Claude (claude.ai or the desktop app): Customize → Plugins → Add → Add marketplace, and paste this repository's address. Then install **Agneya Dashboard**.

In Claude Code:

```
/plugin marketplace add kaushikgodhani/agneya-dashboard-claude-plugin
/plugin install agneya-dashboard@agneya-publisher
```

You need an Agneya dashboard account. How it works: https://mcp.agneya.io/claude · Privacy policy: https://mcp.agneya.io/privacy
