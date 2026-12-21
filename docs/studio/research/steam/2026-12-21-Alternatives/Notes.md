# How the comparison was made

21 December 2026 • RECKLESS ELEMENTS Studio • Market research only

## Scope

The [earlier validation frame](../2026-12-21-Validation/Methods.md) supplied 23,187 paid, English-supported Windows indie titles listed at US $4.99–29.99, dated January 2023 through September 2026. [Input ledger](../2026-12-21-Validation/Inputs.md). Catalog prices may differ from launch prices. Missing titles, delistings, stores that became paid later and the earlier filters can affect coverage.

I refreshed Valve metadata, including up to 12 [Steam tags](https://partner.steamgames.com/doc/store/tags) and supported player modes. A tag can describe a secondary activity or theme. Current tags and modes can differ from those at release. The 32 screens overlap. Each game can appear once in each matching row. “Solo” requires single-player and no multiplayer flag. This measures requirements for players. It says nothing about solo development.

The screen removes horror, suspected shop or food service games, adult or free flags and limited metadata. The initial frame had 17,962 games and 292 charting titles. During review I added 10 conservative dealer, business or service exclusions and removed 290 games where the catalog and Steam launch dates differed by more than seven days in either direction. For example, the date field for Soulmask read April 2026 despite a [May 2024 Early Access announcement](https://store.steampowered.com/news/posts/?enddate=1716555613&feed=steam_community_announcements). This removes some valid launches too. Smaller errors and errors shared by both sources may remain. The same three groups cleared the chart comparison before and after this change. Full retained frame 17,662 titles plus exclusions.

## Spending

A hit means at least one [weekly top 100 revenue placement](https://partner.steamgames.com/doc/store/top_sellers) in the US, UK, Canada, Australia or New Zealand in any week intersecting the first 60 UTC calendar days, starting with the recorded original Steam date including Early Access when available. The 1,025 previously collected charts cover 205 weeks in each market. A boundary week may capture up to six extra days. Revenue includes spending beyond the base game. Ireland lacked comparable coverage. A chart gives the region but does not identify the buyer’s language. [Game-level ranks](charting.csv) • Underlying matches before exclusions.

For each tag or tag combination, compare with all eligible titles outside that row, weighting the other games’ chart rate by the row’s release-quarter and catalog price mix. Bands are $4.99–9.99, $10–19.99 and $20–29.99. The exact conditional test sums hypergeometric distributions across strata. Holm correction covers the 32 one-sided primary tests at 5%. [Results](markets.csv) • [Original plan](Design.md). Alternative filters are exploratory and corrected within each filter. “No legacy targets” drops Automation, Incremental, Open World Survival Craft and Bullet Heaven tags. “Small publisher proxy” only means matching publisher and developer names. It cannot establish team size. Tags, marketing exposure, existing audiences, budgets and publisher relationships can confound results. These are retrospective associations.

## English-language interest

[Valve review queries](https://partner.steamgames.com/doc/webapi/IUserReviewsService) use English, Steam purchases only, all recommendations, sorted by creation date, from launch through day 60. A language label cannot locate a buyer. Gift, refund and review-writing behavior can affect the results. No conversion to units or dollars was applied. For qualitative observations, I additionally skipped reviews marked as free or updated after day 60. [Feedback and original review links](<Buyer feedback.md>).

The original sample used a fixed hash ordering within each market, taking up to 25 recent releases. I dropped ten unique games after the extra checks without replacing them. [Final sample](outcomes.csv) covers 665 titles across 781 memberships. The extension covers every eligible recent release in eight selected markets. I chose these after the initial comparison to check promising smaller groups and contrast them with other markets. Differences in these descriptive outcomes have no confirmatory significance claim. For the other 24 markets the small review samples are particularly noisy. Some existing review totals were reused after matching the app and launch date. Each game counts once per group irrespective of how many reviews it has.

## Verification

PowerShell, Python and curl used existing Studio records and read-only Valve queries at no additional spend. The main rework was rerunning the comparison with extra filters. The verification script checks cohort membership, title and chart counts, adjustments, overlapping review totals, full-group thresholds and local report links. The raw temporary pages are discarded. Review references preserve the specific public source links. Results can be checked from the CSVs without downloading the pages again.
