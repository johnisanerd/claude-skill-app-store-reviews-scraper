# Gotchas: app store reviews scraper (johnvc/apple-app-store-reviews-api)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event, dominated by a per-review fee. At the time of writing: $0.0015 per review returned, plus a $0.02 one-time setup fee per run (it covers initialization and the optional app-name lookup) and negligible per-run start and per-result fees. Confirm the live price on the Store card or with `apify actors info "johnvc/apple-app-store-reviews-api" --json --user-agent apify-awesome-skills/apify-app-store-reviews-scraper 2>/dev/null` (look at `pricingInfo`).

Estimate before running: cost is about $0.02 + (`max_reviews` times the number of apps times $0.0015).

- 100 reviews, one app: about $0.17.
- 500 reviews, one app: about $0.77.
- 1,250 reviews (the iOS unlimited cap), one app: about $1.90.
- 100 reviews for each of 10 apps in one run: about $1.52.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Batch multiple `product_ids` into one run: the setup fee is charged once per run, not per app. `max_reviews` is the per-app cost cap.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| Empty dataset | Wrong `product_id`, no reviews in that country store, or a macOS app with `include_macos` false | Verify the ID in the App Store URL; try `country: "us"`; set `include_macos` true. |
| Wrong app returned | `app_name` resolved the top search match, which was a different app | Rerun with the exact `product_ids`. |
| Fewer rows than `max_reviews` | The store had fewer reviews for that app | Expected; `total_page_count` shows how many pages existed. |
| `review_date_iso` is null on some rows | Best-effort date parsing hit an unfamiliar locale format | Use the raw `review_date` string for those rows. |
| No `helpful_count` on most rows | Only reviews with helpfulness votes carry the parsed counts | Expected; treat the fields as optional. |
| `sort` seems ignored | The app is macOS; macOS reviews always come back most recent | Expected platform behavior, not a bug. |

## Actor-specific notes

- Either `product_ids` or `app_name` must be provided; both empty fails the run.
- Pages hold about 25 reviews on iOS and 10 on macOS; `max_reviews: 0` means unlimited up to 50 pages (about 1,250 iOS or 500 macOS reviews per app).
- `country` drives both the storefront and the locale of review text and dates.
- `start_page` (1-based) resumes a long pull past the page cap.
- Dedupe across runs on `review_id`.
- `reviews_for_current_version` is app-level context repeated on every row, not a per-review count.
- Multiple `product_ids` run sequentially in one run; each row carries its own `product_id`, `app_platform`, and `app_country` so multi-app datasets stay separable.
