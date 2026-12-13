# Colecta for Claude

Ask Claude about **your own Instagram** — what's working, why reach dropped, which format to post next, and how a reel holds attention — answered from the exact numbers Instagram reports for your account.

This plugin connects Claude to [Colecta](https://www.colecta.ai)'s remote MCP server and adds a skill that keeps answers grounded: every figure comes from a tool result, posts are compared with your own usual rather than internet averages, and thin accounts are flagged instead of over-read.

## What you need

- A [Colecta](https://www.colecta.ai) account with a connected Instagram **Professional** (Business or Creator) account.
- An active Colecta plan or the 14-day free trial.

The first time Claude uses a Colecta tool, you'll be asked to sign in to Colecta (OAuth). No keys or tokens go in any file.

## What's included

- **MCP server** `colecta` → `https://mcp.colecta.ai/v1` (streamable HTTP, OAuth 2.1 with PKCE).
- **Skill** `read-my-instagram` — how to answer Instagram questions with the tools, without guessing.

## Tools

| Tool | What it does |
|---|---|
| `get_account_summary` | Handle, followers, posts stored, days of history, niche, per-post averages, and an `is_thin` flag |
| `get_posts` | Your posts with exact metrics, sorted by recent, views, saves, shares, reach or replays |
| `search_posts` | Find your posts by caption text or date range |
| `compare_posts` | Compare specific posts side by side |
| `get_account_trend` | Daily reach (followers vs non-followers), follows and unfollows |
| `get_format_breakdown` | Reels vs carousels vs images |
| `get_audience` | Age, gender, country and city (Meta's estimates; 100+ followers) |
| `analyze_reel` | Start a reel read: hook, structure, cuts and on-screen text, with timestamps (uses your reel allowance) |
| `get_reel_read` | A reel read's progress and findings |
| `list_reel_reads` | Your recent reel reads |

Everything is **read-only** on Instagram: nothing can post, comment, message or follow. The reel tools appear only when reel reads are turned on for your account.

## Example questions

- "What's been working on my Instagram this month?"
- "Why did my reach drop last week?"
- "Should I post more reels or carousels?"
- "Read my last reel and tell me where the hook is weak."

## Links

- Setup guide: https://www.colecta.ai/mcp
- Privacy policy: https://www.colecta.ai/privacy
- Terms: https://www.colecta.ai/terms
- Support: contact@colecta.ai

## License

MIT
