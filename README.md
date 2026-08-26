# BacklinkMCP

**Backlink & domain-authority data for AI agents.** The Ahrefs alternative your agent can actually use.

BacklinkMCP is a remote [MCP](https://modelcontextprotocol.io) server + REST API for domain authority and backlink graphs — built so any coding agent, chatbot, or script can query it directly, no dashboard required.

🌐 **Website / live demo:** https://backlinkmcp.com

## What it does

Eight tools — six read our proprietary web-scale link index with editorial-authority scoring (weighted toward high-trust wiki/edu/gov/news referrers — resistant to link-farm inflation), one fetches linker homepages to confirm a live href today, and one Pro tool runs an AI-visibility panel:

| Tool | What it returns |
|---|---|
| `domain_authority_score` | Authority score (domain_rating style) + referring-domain count |
| `top_linkers_for_domain` | Top 25 domains linking to a target, ranked by the linker's own authority |
| `backlinks_for_domain` | Full backlink payload: total inlinks + top ranked linking domains (25 free / 100 Pro) |
| `find_link_prospects` | Backlink-gap: domains linking your competitor(s) but not you, ranked by authority — a warm-outreach shortlist |
| `flag_toxic_links` | Audits the low-authority tail of a link profile for spammy linkers — disavow candidates |
| `common_linkers` | Domains that link multiple targets at once — who links your whole niche |
| `verify_link_live` | Fetches linkers' homepages in real time and confirms an actual `href` to the target exists today |
| `ai_visibility_report` | Pro: multi-model share-of-voice panel (daily credit cap; not unlimited) |

**What it's built for:** fast agent-side signal — authority checks, competitor link-profile skims, backlink-gap and disavow audits, expired-domain evaluation — served instantly from a proprietary index, with `verify_link_live` for a homepage href check today. Index tools are domain-level (referring domains + authority, not per-link URLs or anchor text). For continuous day-to-day link-velocity monitoring, a dedicated crawler like Ahrefs is still the better fit.

## Install (MCP)

Add as a remote MCP server in Claude Desktop, Claude Code, Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "backlinkmcp": {
      "url": "https://backlinkmcp.com/api/mcp"
    }
  }
}
```

Claude Code one-liner:

```bash
claude mcp add --transport http backlinkmcp https://backlinkmcp.com/api/mcp
```

## REST API

No key needed for the free tier:

```bash
curl "https://backlinkmcp.com/api/v1/authority?domain=stripe.com"
curl "https://backlinkmcp.com/api/v1/backlinks?domain=stripe.com"
```

Example response:

```json
{
  "ok": true,
  "domain": "stripe.com",
  "authority": {
    "domain": "stripe.com",
    "found": true,
    "domain_rating": 80.9,
    "referring_domains": 702082,
    "links_out": 5244
  }
}
```

## Pricing

- **Free** — 10 lookups/day (per IP, no signup; or per key once you sign up). REST + MCP.
- **Pro ($19/mo, operator-issued)** — unlimited daily lookups + 100-row linker lists. Self-serve checkout is not live; request via hello@backlinkmcp.com.

(Ahrefs has MCP on paid Ahrefs plans. BacklinkMCP's free remote MCP does not require an Ahrefs plan.)

## Example prompts once installed

- "What's the domain authority of my competitor example.com?"
- "Who are the top editorial sites linking to nytimes.com?"
- "Is this expired domain worth buying — does it have real backlinks?"

---

This repository hosts documentation only. The service runs at [backlinkmcp.com](https://backlinkmcp.com).
