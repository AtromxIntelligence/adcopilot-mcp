# Google Ads MCP server for Claude, ChatGPT and Cursor, hosted by AdCopilot

[![AdCopilot MCP connector](https://glama.ai/mcp/connectors/cloud.adcopilot.mcp/ad-copilot/badges/score.svg)](https://glama.ai/mcp/connectors/cloud.adcopilot.mcp/ad-copilot)

**Run your Google Ads from the chat you already use: Claude, ChatGPT, Gemini CLI, Codex or Cursor.**

[adcopilot.cloud](https://adcopilot.cloud) · [Start free](https://app.adcopilot.cloud/signup) · [Plans](https://adcopilot.cloud/pricing) · [Security](https://adcopilot.cloud/security) · [Tutorials](https://adcopilot.cloud/tutorials)

AdCopilot is an AI agent for Google Ads, made and run by [Atromx Intelligence](https://atromx.com). You add one
connector to the AI client you already use, sign in with your own Google account, and manage Google Ads in plain
language. The same connector reaches Google Analytics, Google Search Console and Google Tag Manager, so one
conversation can tell you whether a conversion was being counted when the money went out.

Microsoft Advertising, TikTok Ads, X Ads and Amazon Ads have connectors of their own. LinkedIn Ads and Meta Ads each
have one that only reads.

AdCopilot audits wasted spend, builds campaigns, and adjusts budgets, bids, keywords and negative keywords when you
ask. It proposes each change first, and new campaigns start paused. It never removes a campaign, ad or keyword in one
step. Where removal is offered, the first request removes nothing and shows what would go. Removal is not offered in
ChatGPT or Codex. No tool deletes an ad group or an asset. A negative keyword is taken out as an ordinary change,
proposed first.

## Setup

1. **Connect Google Ads.** Sign up at [app.adcopilot.cloud](https://app.adcopilot.cloud/signup) with Google, and
   connect the Google Ads accounts you want to use.
2. **Add AdCopilot to your AI client.** In Claude and in ChatGPT, add the AdCopilot plugin and press Connect: it fills
   in the address for you. In other clients, add the connector `https://mcp.adcopilot.cloud/mcp`. Then sign in with
   Google (OAuth) and approve it.
3. **Ask.** Start a new chat and type "Get me started with AdCopilot".

The steps for each client are at [adcopilot.cloud/connect](https://adcopilot.cloud/connect). The connector is hosted,
so there is nothing to run.

Google asks for a passkey when you connect Google Ads. If you have none, create one at
[g.co/passkeys](https://g.co/passkeys). Google can take up to 7 days to accept a new one.

AdCopilot connects to Google Ads through its own Google Cloud project, with your Google sign-in. If you want
programmatic access to Google Ads for your own software, get your own Google Cloud account and apply for Google
Ads API access there.

## In Claude: the plugin

AdCopilot's plugin is listed in Anthropic's plugin directory, and its files are public at
[adcopilot-claude-plugin](https://github.com/AtromxIntelligence/adcopilot-claude-plugin) (MIT). It bundles this
connector and adds the steps the connector cannot take for you, such as what to click in Google's own screens. They
come as commands. In Claude Code you type `/adcopilot:setup`, `/adcopilot:launch`, `/adcopilot:measure`,
`/adcopilot:audit`, `/adcopilot:daily`, `/adcopilot:weekly` and `/adcopilot:negatives`. On the web and in the Claude
desktop app the same commands are `/setup`, `/launch` and so on.

There are two steps, and people often miss the second:

1. Add the plugin.
2. **Sign in to the connector it brings with it.** On the web and in the Claude desktop app, use the plugin's own
   **Connectors** tab. In Claude Code, use `/mcp`. There is nothing to add by hand. In Claude Code, a copy of the
   connector that you added by hand hides the plugin's own.

Then run `/adcopilot:setup` in Claude Code, or `/setup` on the web and in the desktop app. It says what is connected,
what is not, and where to go for each. You connect your Google products in AdCopilot, at
[app.adcopilot.cloud](https://app.adcopilot.cloud), and not in Claude. If a fresh sign-in says that nothing is
connected yet, connect them there.

## Why AdCopilot

- **It runs in the chat you already use.** Once your accounts are connected, you ask in the chat. AdCopilot's own
  dashboard is there for your accounts, your team and billing.
- **It is careful with a live account.** AdCopilot proposes each change first. For a hard stop, set your AI client to
  ask before AdCopilot's write tools: Manual mode in Claude, with those tools on Needs approval; in Cursor, set the run
  mode to Allowlist and keep them off the allowlist (Cursor's cloud agents never ask).
- **Your login, your data.** Every Google Ads change runs on your own Google sign-in, and no password is shared.
  Queries run live against your account (audit reads are cached for up to 5 minutes, and a saved audit's findings are
  kept for 180 days). AdCopilot trains no AI model on your Google data. Your AI client holds the chat, with what each
  tool returned, under its own terms and your settings there.
- **It is built for teams.** Each teammate signs in with their own Google account, and every change is attributed to
  them. The workspace owner switches each Google Ads account on or off.

## What it does

- **Audits wasted spend.** It finds the search terms and keywords that cost money without converting, and the times of
  the week that lose money.
- **Builds campaigns.** Search and Performance Max, with ad groups, responsive search ads and assets. Each campaign is
  created paused.
- **Changes what you ask for.** Budgets, bids, keywords, negative keywords, locations, ad schedules and bid adjustments
  for devices.

To stop a campaign, an ad or a keyword, it pauses it.

## Works in

Claude (desktop and claude.ai) · Claude Code · ChatGPT · Gemini CLI · Codex · Cursor. ChatGPT makes changes where its
plan allows them. Setup guides: [adcopilot.cloud/connect](https://adcopilot.cloud/connect).

## Pricing

**5-day free trial of every ad platform** for your first workspace, with no card to start. The trial needs a card after
1,000 operations. With a card, the plan you pick is charged when the trial ends unless you cancel. Without one you move
to Free, which covers Google only, with one Google Ads account and 10 operations a day. Paid plans start at $19 a
month, plus tax where it applies. Bigger plans add ad platforms, ad accounts, daily operations and people. Plans and
the trial's rules: [adcopilot.cloud/pricing](https://adcopilot.cloud/pricing).
[Start here](https://app.adcopilot.cloud/signup) or ask support@adcopilot.cloud.

## Coverage and limits, stated plainly

- **Google Ads first.** Within Google it also reaches Analytics, Search Console and Tag Manager. Microsoft
  Advertising, X Ads, Amazon Ads and TikTok Ads have connectors of their own. LinkedIn Ads and Meta Ads each have one
  that only reads. Shopify, WooCommerce and HubSpot connect read only.
- **No SOC 2 and no ISO 27001.** Google has verified the sign-in AdCopilot uses for Google Ads, Analytics, Search
  Console and Tag Manager. That is about the sign-in. It is not a security audit or an endorsement.
- **On its own, AdCopilot only reads.** It reads the ad accounts you connect for its daily check-in email, its weekly
  summary and its dashboard. It also checks pages of the Search Console sites you connect. None of this changes
  anything in your accounts. Every change happens when you ask.

---

AdCopilot by [Atromx Intelligence](https://atromx.com), an AI agent for Google Ads. This is not Google's own server:
AdCopilot's Google Ads tools are implemented in our fork of Google's open-source MCP server (Apache-2.0) and in
AdCopilot's own code.

Google Ads, Google Analytics, Google Search Console, Google Tag Manager and Gemini are trademarks of Google LLC. Claude
and Claude Code are trademarks of Anthropic, PBC. ChatGPT and Codex are trademarks of OpenAI, L.L.C. Cursor is a
trademark of Anysphere, Inc. The other product names belong to their owners. AdCopilot is an independent product and is
not affiliated with, endorsed by, or sponsored by any of them.
