---
name: news-pwa-category-tuner
description: Tune or extend categories, filters, article rules, and RSS sources for personal vanilla JavaScript news PWAs. Use for Main / Category / Filter changes, source selection, count mismatches, empty states, and cache updates.
---

# News PWA Category Tuner

## Project and specification

- Default to `C:\Users\sweet\projects\news-pwa`. Use its active checkout and treat archived copies as migration records. Apply this workflow to another personal news PWA when the user specifies it.
- Read the active project's `README.md` first. For news-pwa, it defines the current genres, category and filter labels, source priorities, article inclusion and exclusions, and UI behavior. Check the live implementation and flag discrepancies relevant to the request.
- Before editing, check `git status --short --branch` and `git remote -v`. For the default project, the expected remote is `https://github.com/HaTsu-hatsushima/news.git`. Inspect `script.js` and `index.html`, plus `style.css` for UI changes and `sw.js` for cache changes. Briefly explain the intended change in plain language.
- Preserve the existing UI and vanilla JavaScript structure. Keep changes local and reuse the project's helpers. Route staging, commits, pushes, and deployment to the save/publish workflow when requested.

## Category and filter design

1. Identify wanted and unwanted articles and candidate sources before broadening queries. Decide whether the change needs a Main, a Category within a Main, or just a Filter. In news-pwa, start with `CONFIG.mainTags` and `CONFIG.categoryTags`.
2. Show only the Category and Filter chips for the active Main / Category, without inheriting unrelated generic filters. Keep genre feeds separate unless the user explicitly requests a mixed feed and accepts its tradeoffs. Keep favorite-person chips separate from fixed browsing filters and preserve their saved state.
3. Follow the project's selection behavior. In news-pwa, choose Filter `すべて` when Main or Category changes, and return to it when the active Filter is pressed again.
4. Keep fixed filters easy to explain. Prefer one primary filter when counts need to add up. Use `その他` when relevant articles do not fit a fixed filter and the category supports it. Allow overlapping filters when the user wants that behavior.

## RSS, source selection, and article rules

1. Trace the selected category through query generation and fetching, then tagging and rendering. In news-pwa, inspect `buildTopicQueries`, `fetchNewsByQueries`, `inferTags`, `utilityFilterTags`, `matchesSpecialFilter`, and `applyFilterAndRender`. Check which direct RSS, Google News, proxy, and JSON fallback paths the category actually uses before changing their order or coverage.
2. Add focused queries and reuse source/fetch helpers. Keep fixed filter labels and keyword rules together for each category. Match normalized title, description, and source as appropriate. Apply explicit exclusions before inclusion checks, and add priority terms only when the category needs ranking or source selection beyond the default. Use separate, stricter inclusion and exclusion rules for event-only filters when needed.
3. Keep article eligibility and special-filter matching in shared helpers used by the list and badges. Preserve newest-first sorting and keep the latest copy when deduplicating content. In news-pwa, reuse `sortByDateDesc` and `dedupeLatestByContent`. Preserve the existing storage behavior for cached news, favorites, and saved articles.
4. In single-source mode, show and count only items from the selected source. If source matching is unstable, inspect or add per-source logs before rewriting article rules. Normalize inconsistent source labels using reliable identifiers where available, and check that valid fallback items are not dropped in modes where they belong.

## Counts, empty states, and fetch failures

- Recompute badges from the same eligible article set and filter predicates as the visible list. Check source selection, deduplication, relevance filtering, and any later post-processing on both paths. If counts overlap, verify whether the rules are intentionally overlapping or should use primary-filter buckets.
- Show a clear message for zero matching articles, with category- or filter-specific wording when the criteria are strict. Distinguish a successful empty result from a fetch failure. If the category already supports a last-good fallback, keep that data through a transient failure.
- When summaries offer little information, simplify or hide the affected detail section to avoid placeholder-heavy output.

## Cache and verification

- For browser-visible logic changes in news-pwa, bump both `script.js?v=...` in `index.html` and `CACHE_NAME` in `sw.js`. For other projects, use their asset and service-worker versioning scheme.
- If the old UI persists, check the served script URL and service-worker cache first. For a deployed build, confirm the host is serving both updated versions. When checking Safari or the installed PWA, reload using the app's documented cache-refresh steps.
- Run `node --check script.js` and `node --check sw.js` for news-pwa JavaScript changes. Use the project's local preview when available to check chip visibility and reset behavior, positive and negative article matches, single-source and fallback behavior, badge/list agreement, and the zero-result message. Report the changed files, behavior, and verification results.
