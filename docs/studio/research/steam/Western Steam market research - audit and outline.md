# Steam market research for RECKLESS ELEMENTS

**21 December 2026 · Evidence audit and research outline**

## The decision this research serves

Which underserved or proven Steam subgenres can this Studio realistically enter with a paid English-first PC game, and what do paying players in those subgenres repeatedly value or reject?


**Current decision.** The old files establish no winning subgenre for these buyers. Start with the existing release records to save collection work. Build a small common-window comparison across several gameplay groups before paying for data or deciding which category merits a deeper sample.

## Audit of the existing work

| Existing work | Audit result | Use in the new study |
|---|---|---|
| Broad non-shop storefront audit | The correction yielded 4,694 titles in the broad sample and 6,351 unique eligible titles across the supplemented searches. It compared Windows titles first paid from 2025 through June 2026 within a $4.99–$19.99 U.S. price band. Storefront review totals were observed at one date. The sample mixes different ages, overlapping tags and different launch reach. A U.S. storefront view establishes availability and price in that view. | Reuse as a discovery list and a source of coverage checks. Recollect comparable language-filtered and age-aligned review totals. Label review availability and geography independently. |
| FMV recommendation | Among the eight checked AI-disclosing FMV leaders, 56,386 of 58,236 worldwide purchase reviews were in Simplified Chinese, and 725 were in English. That language split describes the reviewed titles. The eight were selected for worldwide performance and cannot measure all English-first FMV demand. | Remove this finding from the Studio’s Western buying-demand ranking. Include English-first FMV only if it qualifies on the same terms as other categories and the evidence meets the same standard. |
| Remaining AI-disclosing groups | After removing known FMV, 31/226 Co-op, 12/88 Dating Sim, 8/62 Roguelike Deckbuilder and 4/22 Open World Survival Craft titles reached 100 displayed reviews. The small survival-crafting denominator, mixed tags and mixed-age review totals prevent a reliable ranking for this audience. | Keep titles and percentages as historical comparisons. Use separate release cohorts and a narrower, player-facing subgenre definition. |
| AI disclosure labels | The old comparison looked at recorded disclosures, which describe public statements about shipped content. It has no reliable record of private coding, internal tools or never-shipped asset exploration. Disclosure groups differ in visibility, genre mix and studio resources. | Record the type of disclosed use and evidence date. Treat it as a secondary slice. Remove any claim that AI use caused a sales benefit or penalty. |
| Same-age API collection and anonymized review analysis | The prior niche study used Valve’s purchase-review and date filters successfully, and retained sample sizes, rule definitions and anonymized findings. Its games were selected as examples for a single concept. | Reuse the measurement method. Keep concept-specific findings outside the new category decision. Use a systematic selection of games and reviews in the next pass. |

The biggest error was using a worldwide review ranking to answer a question about an English-speaking Western audience. The arithmetic reproduced. The market recommendation exceeded what those fields could support.

[Original audit and sources](<2026-12-20/Steam demand.md>) · [Non-shop audit](<2026-12-20/Non-shop market audit.md>) · Machine-readable records · [Official content survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey)

## What qualifies as evidence

| Evidence | What it can answer | What to record |
|---|---|---|
| Country-level Steam sales disclosed by a developer or available for an authorized Studio app | How many paid copies a title sold in the target countries during a stated window | Countries, platform, dates, denominator, net or gross unit definition and direct source. Keep cross-platform or worldwide milestones in their own columns. |
| English-language Steam-purchase reviews over a common launch window | How much observable English-language buyer activity titles attracted relative to each other | English count, worldwide count, English positive and negative counts, exact dates, Steam purchase filter, response status and collection date. English reviews can come from anywhere. |
| UK or U.S. storefront availability, localization and price | The offer the buyer could see in the supported market | Country, date, currency, regular price versus discount, and whether the source is historical. English interface or audio establishes support. |
| Purchase reviews read in context | What buyers praised, disliked, requested or compared with other products | Steam app ID, anonymized review reference, time, recommendation, theme, sentiment and a paraphrase. Report how many independent titles show each pattern. |
| Regionally reported wishlists, demos and playtests on a Studio-owned app or consented recruitment in target countries | Whether the Studio’s specific product attracts interest or earns repeat play | Country when directly supplied, recruitment channel, sample size, exposed audience, actions and period. Report visits, wishlists, play and paid purchases separately. |

Valve’s public review endpoint supplies language, dates and purchase status. Use country-level data only when a source explicitly reports it. For portfolio decisions, a worldwide English-language review comparison is a useful screen. A claim about target-country sales requires target-country evidence. [Valve review API](https://partner.steamgames.com/doc/webapi/IUserReviewsService) · [Regional wishlist reporting](https://partner.steamgames.com/doc/marketing/wishlist/reporting) · [UTM analytics](https://partner.steamgames.com/doc/marketing/utm_analytics)

## Research outline

### 1. Freeze the release sample before looking at outcomes

- Use original paid Windows base games on Steam. Use the first day the title could be bought, including Early Access. The initial pass covers 2025 through the third quarter of 2026 so each title has a complete 60-day window at the snapshot date. Use 90 days as a secondary check where mature.
- Discover titles from a consecutive, date-sorted release list. Cross-check against a second catalog and targeted tag searches. Keep a separate tag supplement and show where it found titles the date-sorted frame missed. Never combine different coverage as though it were one census.
- Prespecify inclusion based on English support at launch, intended gameplay, paid base-game status and price. Use actual U.S. launch prices where verified. Compare price bands of $4.99–$9.99, $10–$19.99 and $20–$29.99. Record cheaper and more expensive examples separately to test price-band bias. Mark missing prices or historical English support as unknown and count them in coverage.
- Include releases with zero qualifying reviews. Record unavailable pages, duplicates, uncertain dates, and classification disputes as separate outcomes. Exclude shop management on the basis of the central activity. A title word is a screening clue. Record franchise, publisher, production footprint and prior visibility where documented so recognizable IP and larger productions stay visible in the comparisons.
- Classify each game by what buyers do in a typical session. Keep a primary gameplay grouping and secondary tags. Use the same rules for high- and low-review games. Freeze rules and App IDs before collecting the review outcome. Where a full count is impractical, take a seeded sample within each release quarter, price band and gameplay group. Publish the sampled denominator and covered share.

**Output:** A deduplicated game table, classification rules, price and date evidence, exclusions with reasons, and coverage by release cohort.

### 2. Measure the English-language purchase response

- Query Valve for English and all languages separately. Use Steam purchases only, the same app and first 60 UTC dates, and the same off-topic filtering rules. Record the exact parameters and UTC snapshot. Verify returned review dates and language on a nonzero result. Store query errors separately from genuine zeros. A first-release date from the storefront may differ by a day across time zones.
- Compare the median and spread of 60-day English purchase-review counts, including zeros. Show the shares reaching 30, 100 and 500 as transparent comparisons. They are activity thresholds, with no direct mapping to sales or profitability. Report recommend rates with review denominators. Add 30-day and 90-day checks to see whether the ordering depends on the window.
- Compare within release quarter, price band and credible production peers. Keep actual launch discounts, paid release form, known publisher or franchise exposure and early demos as available context. Leave missing values visible. Show how results change when the largest title is removed, when groups overlap, and when the definition of a close competitor gets narrower.
- Show supply beside demand. Report the number of eligible new competitors and the count and share meeting each activity benchmark by quarter. Track announced direct competitors with their dates separately. A small catalog by itself can reflect limited demand. A candidate for underserved demand needs recurring buyer interest plus a specific unmet need that shows up across comparable games.
- Record disclosed AI as pre-generated player-facing assets, live-generated features, another documented use, or no public evidence. A title without a statement belongs in the last category. Report how many comparable releases are in each slice and leave the effect unresolved when the groups are too sparse or dissimilar.

**Output:** A shortlist of subgenres ranked by repeatable English-language purchase activity, with sample sizes, spread, sensitivity checks and a separate country-evidence column. Leave weak or conflicting comparisons unresolved.

### 3. Read why players bought, stayed and stopped

- For each shortlisted subgenre, sample several games across the low, middle and high review-count bands. Include games close to the Studio’s scope. Sample launch-window English purchase reviews systematically. Add a separate set of later reviews for persistence and post-launch issues. Keep the two sets distinct.
- Code praise and complaints separately for the central activity, session structure, progression, repetition, controls, performance, multiplayer and content value. Count a theme once per review. Preserve mixed reports and material counterexamples. Recode a small sample and report disagreements or changes to the rules.
- Check whether players praise a feature in several independent comparable titles, whether the feature is present in stronger sellers, and whether buyers complain when its implementation falls short. Report the number of games and reviews behind each claim. Check announced competitors separately as potential supply.

**Output:** A feature evidence table showing observed behavior or buyer statements, named comparable releases, opposing evidence and what still needs a Studio test.

### 4. Convert the evidence into a Studio decision

- Advance a subgenre when several comparable products show buyer activity, the result holds without the largest title, and players across multiple games value an activity the Studio can deliver. Quote country-level evidence where it exists. Where it is missing, keep the finding at the language-proxy level and verify buyers in the target countries before treating it as a geographic opportunity.
- Estimate what it would actually cost the Studio to reach the qualifying games’ standard. Include production time, support and marketing. If reliable net receipts per copy are available, show break-even copies as total recoverable cost divided by net receipts per paid copy, rounded up. Use sales ranges only when their sources and scope can be defended.
- Finish with a decision sheet for the creator. For each leading subgenre, record English demand, directly measured geographic demand, the required feature set, comparable production scope, estimated cost, the strongest reason to pass and one test that would change the decision.

**Output:** A short, sourced decision memo with a retain, investigate or pass decision for each subgenre. A category without adequate evidence stays open. This outline ends at a research decision.

### First pass

1. Produce the eligible app list from the saved release frame and fill the third quarter of 2026. Read the Store page to verify first paid dates and launch language for the comparison sample.
2. Run the two review queries per sampled title. Save the results as one row per app, with the columns defined in the evidence table above.
3. Return one table by gameplay group and price band, with English review counts, release supply, time-window sensitivity and gaps. Advance only the groups whose results justify reading the underlying reviews.

## The query method works on real titles

I verified first available dates on the Store pages, then read the first 60 days of purchase reviews directly from Valve. The four games were chosen as a filter check because their earlier displayed review counts were close to 100. Treat the results as a check of the method.

| Game | First available | Earlier displayed total | 60-day English | 60-day worldwide |
|---|---|---:|---:|---:|
| [Spinny Dungeon](https://store.steampowered.com/app/2837790/) | April 6, 2026 | 99 | 46 | 75 |
| [Infinite Cards](https://store.steampowered.com/app/3833300/) | March 27, 2026 | 104 | 35 | 61 |
| [Adaptory](https://store.steampowered.com/app/2201620/) | January 26, 2026, Early Access | 99 | 74 | 82 |
| [Duck Side of the Moon](https://store.steampowered.com/app/2959770/) | May 7, 2026 | 100 | 68 | 79 |

For each of the eight queries, positive plus negative matched the total, and the returned review fell within the requested dates. The English responses returned English-language reviews. This verifies the proposed measurement, and the four games establish no ordering between categories. [Valve review API](https://partner.steamgames.com/doc/webapi/IUserReviewsService)

## Checkpoint

The saved Python verification scripts reproduced the December audit. PowerShell and curl ran the eight public Valve queries after the first request hit a network restriction and was retried with approval. Official Steamworks sources were checked for review filters, regional wishlists, attribution and AI disclosure. Additional spending was zero. The scope assumptions still to confirm are the country grouping, price bands and how the Studio defines a commercially worthwhile result.
