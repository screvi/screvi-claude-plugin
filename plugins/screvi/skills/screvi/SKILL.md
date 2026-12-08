---
name: screvi
description: Use when the user asks about things they have read, highlighted, saved or noted (books, Kindle/Kobo/Apple Books highlights, saved articles, newsletters), wants quotes on a topic from their own reading, a daily review, or to save/tag/organize articles and highlights in Screvi.
---

# Screvi

Screvi holds the user's reading library: highlights and notes from books and articles, plus saved articles (read-it-later). The `screvi` MCP server exposes it.

- First use: if tools return an auth error, tell the user to run `/mcp`, pick `plugin:screvi:screvi` and sign in. A Screvi account is needed (14-day free trial at https://screvi.com).
- Finding ideas: use `search` (semantic, by meaning) for questions like "what have I read about habits?". Use `list-highlights` / `get-highlights-by-tag` for exact filters.
- Quote the user's highlights verbatim and name the source (title, author). Do not invent highlights.
- Articles: `search-articles`, `get-article`, `save-article` for URLs, then `mark-articles-read`, `archive-articles`, `set-articles-later`.
- Review: `daily-review` or `random-highlights` to resurface what they read.
- Writes (`create-highlight`, `update-*`, `delete-highlights`, tags): confirm before deleting anything.
