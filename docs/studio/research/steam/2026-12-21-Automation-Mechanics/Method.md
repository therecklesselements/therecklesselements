# Reading and checking the automation mechanics study

## Selection

The nine games are the complete charting subset from the [111-game study](../2026-12-21-Automation/Method.md). It used Windows indie titles with English support, single-player and no multiplayer flags, US catalog prices of $4.99–29.99 and Steam launches from January 2023 to September 2026. The market definition includes hybrids. Other games can fall outside those filters.

[Valve's revenue rankings](https://partner.steamgames.com/doc/store/top_sellers) cover multiple revenue sources. A hit was a top 100 placement in the US, UK, Canada, Australia or New Zealand in a week overlapping the first 60 days. Prices are catalog observations and rankings are ordinal. Country charts do not identify language. Reviews do not identify buyer country. This report studies buyers of selected titles. It cannot tell us who decided against purchasing.

## Review records

[Valve's review service](https://partner.steamgames.com/doc/webapi/IUserReviewsService) supplied English reviews, purchase type 0, recent sort, both recommendation directions, pages of 100 and cursor pagination. Two disjoint UTC creation windows run from launch through day 60 and from day 61 through 180. I reconciled all 18 windows to Valve's total and positive counts, and the launch figures to the earlier archive.

There were 10,170 launch reviews and 3,986 later reviews. Of those 14,156, I excluded 52 flagged as received for free, 574 edited past their window and 37 blank records in that order. The final screen covers 9,679 launch and 3,814 later comments. Refunds may occur and criticism from refunding buyers is relevant here. There were no missing playtime-at-review values in the usable group. Time reflects the review record, not verified active play.

## Three paths through the evidence

1. **Full text screen.** I counted each [term group](patterns.json) at most once per review. Groups overlap. [Mentions](mentions.csv) can include negations and false matches. Product-specific language influences the totals. A match does not necessarily express demand.
2. **Manual term check.** I read matches in context for five narrower searches. The [audit table](term-check.csv) records 139 matches in 137 reviews. I considered priority or priorities, stats/statistics/graph(s)/chart(s), mass delete/bulk/move multiple/multi-select/select multiple, undo, and blueprint or copy-and-paste wording outside shapez 2. The last search isolates other games because shapez 2 dominated the term. Text about developer priorities, copying a competitor, charts of best sellers and similar false positives is coded other or unclear. “Requested or missing” covers direct requests and observations of a missing control. “Praised” includes listing a feature among benefits. These counts do not cover synonyms exhaustively. One reader coded the passages without independent inter-rater validation.
3. **Specific player accounts.** I inspected a [systematic spot check](spot-check.csv) of 72 comments with at least 150 characters, four per game per period in ascending SHA-256 order of the string steam-automation-21/ followed by the review ID. Additional targeted reads included requests, high-playtime comments and disagreement. The final [evidence table](evidence.csv) contains deliberately selected illustrations. Each original posting time was checked against a narrow Steam query for matching text, language, purchase status, vote and review ID. A single Nova Lands review supports two observations. This is not a representative poll. IDs and links allow verification without hosting review text or reviewer profile lists. Live records may change.

## Playtime checks

The [raw comparison](hours.csv) separates playtime at posting at 1,200 minutes. For four exploratory comparisons, I matched each higher-hour comment to the lower-hour rate for the same title, period, recommendation and comment-length band. Character boundaries are 40, 100, 200, 400, 800, 1,600 and 3,200 after whitespace cleanup. The standardized lower-hour rate weights each matched group by its higher-hour count. Seven of 3,474 higher-hour comments had no comparison group. [Alternative cuts](adjusted.csv) exclude shapez 2, require a US chart appearance or require multiple chart weeks. These descriptive differences do not track the same person over time. There is no causal estimate or claim of statistical significance.

The biggest sources of uncertainty are changing game versions, selective review writing, heavy representation by shapez 2 and different audiences within the nine games. The buyer accounts describe the games during their respective windows. They are not claims about current feature availability.

## Verification record

PowerShell, Python and curl read Valve's endpoints and the earlier local tables. The GitHub connector stored the report, audit and aggregate counts. Public research used no additional spend. The working review text was temporary.
