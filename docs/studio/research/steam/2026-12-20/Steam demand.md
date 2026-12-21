# Steam demand for shop simulators with disclosed AI use

**Studio market research · 20 December 2026 · US storefront, Windows games**


## What the market shows

In a systematic sample of 5,014 games listed at $4.99–$19.99, 867 reached 100 displayed reviews. Of 1,163 with a recorded AI disclosure, 133 reached that level. Management led the 39 individual tags with at least 50 AI-disclosing titles at 19/62 (30.6%). A smaller group, Dating Sim, reached 12/35 (34.3%). The minimum group size reduces noise and affects the ranking. The stronger 1,000-review test changes the leader among those 39 tags to Immersive Sim at 5/78 (6.4%). Many games in these groups overlap.

I then checked two specific tags using [Shop Keeper](https://store.steampowered.com/search/?tags=91114&category1=998&hidef2p=1) and [Open World Survival Craft](https://store.steampowered.com/search/?tags=1100689&category1=998&hidef2p=1) searches. They include games where the tag falls outside the seven shown in the search result. The open-world comparison follows the strong category-level results in [Chris Zukowski’s 2025 study](https://howtomarketagame.com/2026/01/27/what-the-hell-happened-in-2025/). His definitions, prices, and observation date differ.

| Group | 100+ shown, all | 100+ shown, AI disclosed | 1,000+ shown, AI disclosed |
|---|---:|---:|---:|
| Broad sample | 867/5,014 · 17.3% | 133/1,163 · 11.4% | 19/1,163 · 1.6% |
| Shop Keeper search | 91/270 · 33.7% | 30/102 · 29.4% | 4/102 · 3.9% |
| Same search with Management among displayed tags | 48/114 · 42.1% | 18/48 · 37.5% | 3/48 · 6.3% |
| Open World Survival Craft search | 42/96 · 43.8% | 6/25 · 24.0% | 0/25 · 0% |

Survival crafting had the higher share at 1,000 displayed reviews (15/96 versus 17/270). Nine of those 15 survival titles were already sold before 2025. The AI subgroups are too small to establish a reliable difference between 24% and 29.4%. Most AI-disclosing shops fell below 100 reviews. These comparisons did not establish that a secondhand electronics theme, a particular price or a second shop project would be a good investment.

### Checks on the shop result

All rows below use the 100-review threshold and only games with an AI disclosure. Each row is a separate comparison.

| Filter | Shop Keeper search | Broad sample |
|---|---:|---:|
| $4.99–$9.99 | 10/61 · 16.4% | 68/880 · 7.7% |
| $10–$19.99 | 20/41 · 48.8% | 65/283 · 23.0% |
| 2025 | 15/38 · 39.5% | 85/630 · 13.5% |
| January–June 2026 | 15/64 · 23.4% | 48/533 · 9.0% |
| Matching developer and publisher names | 24/82 · 29.3% | 97/965 · 10.1% |
| Also at least 80% positive | 18/102 · 17.6% | 79/1,163 · 6.8% |

The price bands compare different games. A price increase cannot be inferred to cause more purchases. Matching names do not establish headcount, production budget, or publisher independence. Games where Shop Keeper was among the seven displayed tags in the targeted pull reached 19/66 (28.8%) with an AI disclosure, close to the broader shop result. In the original systematic sample, the corresponding result was 6/19.

## What actual customers and developers reported

- [Boba Cafe Simulator’s developers](https://steamcommunity.com/app/3683770/announcements/) reported passing 100,000 Steam copies on December 8. Their [store disclosure](https://store.steampowered.com/app/3683770/Boba_Cafe_Simulator/) describes a part-time team of two and limited AI use in models, portraits, icons and other visuals. It launched in July 2026, outside the sample. This is direct evidence that a small team disclosing AI can find buyers.
- [Retro Rewind](https://newsletter.gamediscover.co/p/how-retro-rewinds-perfect-theme-hit) reported 100,000 copies in its opening week. Its [player reviews](https://steamcommunity.com/app/3552140/reviews/) praise fresh stock and store expansion. Some found restocking repetitive. [Thrifty Business players](https://steamcommunity.com/app/3693650/reviews/) also requested bulk stocking or automation. These are individual comments, not a survey.
- [Returns Outlet Simulator](https://store.steampowered.com/app/3589510/Returns_Outlet_Simulator/) connects uncertain purchases, repairs, and resale. Steam showed 1,104 reviews at 94% positive. The developer disclosed localization and temporary graphics. [Trading Card Shop Simulator](https://store.steampowered.com/app/3444890/) disclosed AI textures and had only 21 reviews at 23% positive. The contrast cannot identify an AI effect.


## Interpreting AI

In the shop search, 61/168 games without recorded disclosure reached the 100-review level (36.3%), versus 30/102 with disclosure (29.4%). There is no reliable way to identify every studio that privately used coding assistants. [Valve's Content Survey](https://partner.steamgames.com/doc/gettingstarted/contentsurvey) focuses on content players receive. Report qualifying uses accurately. [Game Oracle's analysis of 31,003 games](https://www.game-oracle.com/blog/ai-update-2) found weaker results among disclosed games, with much of the difference associated with prelaunch audience size. Its sales estimates rely on reviews. Neither analysis isolates a causal penalty from AI.

## Reproduction and limitations

- [Steam search](https://store.steampowered.com/search/?sort_by=Released_DESC&category1=998&hidef2p=1) supplied the public US-English results, displayed review counts, dates, regular prices when discounted, Windows flag and up to seven tag IDs. Current listings omit removed games and some age-restricted or regionally unavailable titles. [Tag order](https://partner.steamgames.com/doc/store/tags) changes over time and players can add tags. Later tagging of popular games may inflate associations.
- Steam rate-limited an initial full pull. After slowing down, I sampled a 100-result page every 300 results by descending date from offset 19,100, inclusive of January 1, 2025 through June 30, 2026. There were 8,446 distinct results, 8,438 paid Windows games and 5,014 in the comparison band. The two targeted pulls used consecutive pages over the same dates. They overlap the broad sample. Do not add the counts. These are descriptive figures from a time-specific sample, with no adjustment for testing many tags.
- [Valve's review policy](https://partner.steamgames.com/doc/store/reviews) links score-eligible reviews to purchases. A count of 100 is an analytical threshold for buyer activity. Neither threshold measures units, profit, refunds, or launch-window velocity. The English storefront may display [language-specific counts for larger games](https://store.steampowered.com/news/posts/?enddate=1759171907&feed=steam_news), making 1,000 displayed reviews a conservative check. A zero in the CSV means no numeric review count surfaced, including games below ten reviews. A displayed release date can be version 1.0 after earlier paid access. Review accumulation periods vary.
- I linked Steam IDs to the [December 20 FronkonGames snapshot](https://huggingface.co/datasets/FronkonGames/steam-games-dataset/tree/3465405ac8e9d9761f886a9163c16d84973791f9) for recorded disclosure and secondary metadata only. Its tag and review columns were incomplete, so they do not determine the rankings. One price-band game had unknown disclosure and is only in combined groups. Y means the dataset recorded disclosure, N means none recorded, and ? means unavailable.
- Broad sample · Shop search · Survival search · Summary by tag · Shop summary · Survival summary. In the targeted files, use the All games row for each entire search. The tag-specific row restricts results to titles displaying that tag among the seven.
- Run `python analyse.py`, `python analyse.py - shops.csv` and `python analyse.py - survival-craft.csv` from this folder to rebuild summaries from frozen matches. To regenerate the matches, replace the dash with the path to the pinned games.csv and supply the input filename. Percent columns are in points. Low and high are illustrative 95% Wilson limits for the 100-review proportion under a simple binomial model. They ignore page clustering, selection, and overlap. The collection scripts document the original queries. Store offsets drift, so use the snapshot to reproduce the findings.
- Verification used PowerShell, curl, Python and Node. All 336 displayed counts matched the game-level records across seven filters. All 21 filter and threshold combinations passed a script-level interaction check. The Studio catalog was consulted only for feasibility. No paid tools, production changes, assets, or release actions were required.
