# claude-skill-app-store-reviews-scraper

A [Claude and agent skill](https://agentskills.io/specification) that scrapes Apple App Store reviews into structured JSON, powered by the [Apple App Store Reviews API](https://apify.com/johnvc/apple-app-store-reviews-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a numeric Apple product ID or just an app name and it returns one flat row per review: rating, title, body text, author, reviewed version, and ISO dates, across 52 country stores, sorted by most recent, most helpful, most favorable, or most critical. Export to JSON or CSV, or feed the rows straight into a pipeline.

## Install

```bash
npx skills add johnisanerd/claude-skill-app-store-reviews-scraper
```

The skill lives in the `apify-app-store-reviews-scraper/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Apple App Store Reviews API](https://apify.com/johnvc/apple-app-store-reviews-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per review, MCP-ready)
- Companion skill: [claude-skill-app-store-optimization-reviews](https://github.com/johnisanerd/claude-skill-app-store-optimization-reviews)
