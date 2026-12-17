# Colecta for ChatGPT, Claude and MCP clients

Compare saves, reach and shares across your Instagram posts using your own account data. The hosted server works independently of the optional Claude package in this repository.

## ChatGPT

1. In [ChatGPT Plugins](https://chatgpt.com/plugins) on the web, choose **+ → Add custom MCP server**. Your workspace must allow custom plugins.
2. Name it **Colecta**, paste `https://mcp.colecta.ai/v1` as the server URL and select OAuth.
3. Review the warning, create the plugin and continue to Colecta. Verify the returning domain is chatgpt.com before authorizing. If Google sign-in takes you to Today, reopen the plugin and choose **Continue connecting app**.
4. Select Colecta in chat and ask “What is my Instagram handle and how many posts are stored?” Then try “Which three posts got the most saves?”

## Claude and other clients

Use Settings → Connectors → Add custom connector in Claude, or add the URL in any client supporting remote MCP over Streamable HTTP with OAuth, dynamic registration and PKCE S256. Each user signs in to their own account. Never paste an Instagram password, cookie or token in chat.

The Claude package bundles the same endpoint in `.mcp.json` and an optional [analysis skill](skills/read-my-instagram/SKILL.md). Other clients receive instructions and tool descriptions directly from the server. No local installation is needed. Revoke a connection under Colecta Settings → AI integrations.

## What you need

- A [Colecta](https://www.colecta.ai) account with a connected Instagram **Professional** (Business or Creator) account.
- An active Colecta plan or the 14-day free trial.

When you connect, you'll be asked to sign in to Colecta (OAuth). No keys or tokens go in any file.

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

Access is **read-only** on Instagram: nothing can post, comment, message or follow. The reel tools appear only when reel reads are turned on for your account.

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
