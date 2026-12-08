# Proxy agent plugins

[Proxy](https://useproxy.dev) gives AI agents live ads from the Meta Ad Library, Google Ads Transparency Center, LinkedIn Ad Library and TikTok's EU ad library. Use it for creative strategy, marketing engineering and competitor research. Read-only, no API keys, free tier of 20 credits a day.

## What it does

- **Ads by brand:** live ads from the Meta Ad Library (Facebook, Instagram), Google Ads Transparency Center (Search, Display, YouTube), LinkedIn Ad Library and TikTok's EU Ad Library.
- **Ads by keyword:** search the whole Meta Ad Library by topic, filter to ads that have run 90+ days, and split UGC creator videos from polished brand videos.
- **Creative analysis:** image and video ad analysis (hook, main message, verdict) on every plan; Deep Analysis adds video transcripts, scene breakdowns and why an ad works on paid plans.
- **Organic video:** trending TikTok and Instagram videos by keyword or hashtag, and any creator's recent posts.
- **Competitors:** find competitors from a name, domain or market, and get a competitive brief.
- **Tracking:** fetch a brand again later and see which ads are new and which stopped.
- **Output:** an inline ad carousel, creative downloads (paid plans) and shareable ad pages.

| Path | For |
| --- | --- |
| [`hermes/`](hermes) | Hermes Agent plugin (skill + MCP server) |
| [`skills/proxy-ad-research/`](skills/proxy-ad-research) | The skill alone, for Hermes taps, OpenClaw/ClawHub and any Agent Skills client |
| [`skills/<playbook>/`](skills) | One skill per Proxy playbook (`competitor-ad-teardown`, `ad-script-writing`, `winning-product-research`, `product-validation`, `digital-offer-research`, `who-is-advertising`, `brand-ad-audit`, `ad-swipe-file`, `landing-page-teardown`, `holiday-ad-campaigns`, `competitor-ad-watch`, `creative-brief-contact-sheet`, `competitor-ad-momentum`, `competitor-sale-calendar`). Each loads its method with `get_playbook`. [What each delivers](https://useproxy.dev/playbooks) |

## Hermes

Skill only, available now:

```
hermes skills tap add proxy-intell/proxy-agent-plugins
```

Full plugin (skill + sign-in), once it is in the Hermes plugin catalog:

```
hermes plugins install proxy
hermes plugins enable proxy
```

Or add `mcp_servers.proxy` yourself, see [`hermes/README.md`](hermes/README.md).

## OpenClaw

```
openclaw mcp set proxy '{"url":"https://mcp.useproxy.dev/mcp?ref=openclaw","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login proxy
```

Skill: search `proxy-ad-research` on ClawHub.

## Any MCP client

Connect to `https://mcp.useproxy.dev/mcp?ref=agent-plugins`. Setup for every client: https://useproxy.dev/welcome

The canonical skill lives at https://useproxy.dev/SKILL.md. MIT licensed.

## Any agent (skills.sh)

```
npx skills add proxy-intell/proxy-agent-plugins
```

Works with Claude Code, Cursor, Codex and other Agent Skills clients. Add `--all` for every skill or `--skill <name>` for one. Skills run on Proxy: if it isn't connected yet, the skill tells you how (OAuth, no API key).

[![skills.sh](https://skills.sh/b/proxy-intell/proxy-agent-plugins)](https://skills.sh/proxy-intell/proxy-agent-plugins)

## Related

- [Proxy MCP server](https://github.com/proxy-intell/proxy-mcp): every tool, pricing and FAQ
- Other plugins: [Claude plugin](https://github.com/proxy-intell/claude-plugin) · [Cursor plugin](https://github.com/proxy-intell/cursor-plugin)
- Self-hosted, open-source servers (bring your own keys): [Facebook Ads Library MCP](https://github.com/proxy-intell/facebook-ads-library-mcp) · [Google Ads Library MCP](https://github.com/proxy-intell/google-ads-library-mcp) · [LinkedIn Ads Library MCP](https://github.com/proxy-intell/linkedin-ads-library-mcp) · [TikTok Ads Library MCP](https://github.com/proxy-intell/tiktok-ads-library-mcp)

## For AI agents

Hosted MCP server: `https://mcp.useproxy.dev/mcp?ref=proxy-agent-plugins` (streamable HTTP, OAuth on first connect, no API key). Manifest: [`server.json`](server.json). Setup for every client: https://useproxy.dev/llms.txt
