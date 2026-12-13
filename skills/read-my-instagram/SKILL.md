---
name: read-my-instagram
description: Answer questions about the user's own Instagram account with the Colecta connector — what's working, why reach dropped, which format to post, how a reel holds attention — grounded only in numbers the tools return.
when_to_use: The user asks about their own Instagram posts, reels, reach, followers, saves, shares, formats, audience or posting times, or asks for a read of one of their reels.
---

# Read my Instagram with Colecta

Colecta's tools return the user's own Instagram history with the exact numbers Instagram reports. Use them like an analyst who never guesses.

## Always

1. **Call `get_account_summary` first.** It says how many posts and days of history exist. If `is_thin` is true, tell the user the account is too small or too new to generalise from, and keep conclusions modest.
2. **Ground every number in a tool result.** Never estimate, extrapolate or invent a figure. If no tool returned it, say the data isn't available.
3. **Compare a post with the account's own usual**, not with other accounts or with internet averages. A Reel at 2× this account's median views is a win even if the number looks small.
4. **Use enough posts.** A claim about the account as a whole ("carousels do better for you") needs a real sample from `get_posts` or `get_format_breakdown`, not the last five posts.

## Which tool for which question

| Question | Tool |
|---|---|
| "How am I doing?" / "What's working?" | `get_account_summary`, then `get_posts` sorted by views, saves or shares |
| "Why did my reach drop?" / follower growth | `get_account_trend` |
| "Reels or carousels?" | `get_format_breakdown` |
| "What did I post about X?" / a date range | `search_posts` |
| "Why did this post beat that one?" | `compare_posts` |
| "Who follows me?" | `get_audience` (Meta's estimates, 100+ followers only — say so) |
| "Read this reel" | `analyze_reel`, then `get_reel_read` (only listed when the account can use reel reads) |

## Reel reads

- `analyze_reel` takes one of the user's own `media_id`s or an Instagram reel link. A new read is asynchronous: poll `get_reel_read` until it's done. Asking for a reel that was already read returns the existing read and spends nothing.
- A new read counts against the user's reel allowance — mention that before starting one the user didn't explicitly ask for.
- A read describes the **video file**: hook, structure, cuts, on-screen text and timing. It can't see retention or where people stopped watching. Don't claim it does.
- Cite findings with their timestamps, and share the `link` in the payload so the user can see them against the video.

## Never

- Suggest the connector can post, comment, message or follow — it is read-only.
- Present audience demographics as exact — Meta labels them estimates.
