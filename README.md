# Launchdog agent plugin

Launch your product on Launchdog, the weekly launch board, from your coding agent: it drafts the listing from your site, books a free or paid week and adds the badge.

[Launchdog](https://launchdog.dev) is a weekly product-launch board whose makers manage their listings through an MCP server. This plugin connects your coding agent to it and teaches it the launch flow, for Claude Code, Codex and Cursor.

## What it adds

- **The `launchdog` MCP server** (remote). You sign in from your browser the first time your agent uses it, and nothing about you is stored in this plugin.
- **The `launch` skill**: the step-by-step flow from a draft listing to a booked launch week. Your agent drafts the listing from your live site, shows it to you before saving, lets you pick a free or paid week, and for a free launch adds the Launchdog badge to your home page with your OK to commit.

## What it sends and runs

The plugin is text and one server address, so it runs nothing on your machine. Your agent calls the Launchdog MCP server, which reads your public home page to draft the listing and to check the badge. Paid launches return a Stripe Checkout link for you to open: the agent never pays. See the [privacy policy](https://launchdog.dev/privacy-policy) and [terms](https://launchdog.dev/terms-and-conditions).

## Paid options in results

Launchdog adds its own promotion to what your agent shows you: alongside free launches, the skill and tool results suggest our paid launches, upgrades and the Maker Pass. Launching free is always an option, and nothing is bought unless you pay at checkout yourself.

## Set it up

The [plugin setup page](https://launchdog.dev/connect#plugin) has the steps for Claude Code and Codex, from installing to signing in. Then ask your agent to "launch this product on Launchdog". If you had added the Launchdog server by hand before, remove that copy so the tools aren't listed twice.

## More

The tools, their errors and fixes are in the [tool reference](https://launchdog.dev/docs/mcp). Questions: [open an issue](https://github.com/DevStarks/launchdog-agent-plugin/issues).

This folder is generated from the Launchdog app; changes made here are overwritten.
