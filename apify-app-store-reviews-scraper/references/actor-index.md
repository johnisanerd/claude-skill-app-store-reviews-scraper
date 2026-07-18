# Actor index: app store reviews scraper

The primary Actor for this skill, plus the Apple App Store Actors worth chaining when a task needs more than reviews. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Apple App Store | Scrape reviews for an app to JSON | `johnvc/apple-app-store-reviews-api` | community | Pay per review plus a small per-run setup fee. Inputs: `product_ids` or `app_name` (one required), `country` (52 stores), `sort` (iOS only), `max_reviews`, `start_page`, `include_macos`, `normalize_dates`, `parse_helpfulness`. One flat row per review. |

## Chain with other Apple App Store Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Find an app's product ID, or track keyword rankings in App Store search | `johnvc/apple-app-store-search` | Feed the returned app ID into `product_ids` for exact review targeting. |
| Listing details for an app ID (the product page behind the reviews) | `johnvc/apple-app-store-product-api` | Pair listing context with review rows for a full picture of one app. |

## How to extend

1. Search candidates: `apify actors search "app store reviews" --json --limit 20 --user-agent apify-awesome-skills/apify-app-store-reviews-scraper 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/apple-app-store-reviews-api" --input --json --user-agent apify-awesome-skills/apify-app-store-reviews-scraper 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
