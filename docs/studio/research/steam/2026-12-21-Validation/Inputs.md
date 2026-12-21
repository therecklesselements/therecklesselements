# Input ledger · December 21, 2026

| Input | SHA-256 |
|---|---|
| [Plan](Plan.md) | bc1879efba8e0a3756606ce1bd5a67511a22e9c723f5cf3d745fd77ad0e0509e |
| Frozen frame | 369bcd504c00d80f3502fda4bc93be539989f77d770690fc729cdf65a0e90038 |
| [validation-gg.gz](https://github.com/leinstay/steamdb/releases/download/2026-12-20/steamdb.min.json.gz) | eb12b3104d47e8899c82fe94a474d2f2c1c5cf0e51fd92c1f3a84b164878190c |
| [validation-fr.csv](https://huggingface.co/datasets/FronkonGames/steam-games-dataset/resolve/3465405ac8e9d9761f886a9163c16d84973791f9/games.csv) | 7ad4cf951d25c6799cd1fc7f76a46ffbdd02e9c8cef71bfe4574ac981787ab40 |

The original Studio sample, earlier comparison and earlier date flags supplement the catalogs. The measured values used in this test are saved separately from those inputs.

| Steam data | Saved evidence | Public query |
|---|---|---|
| Launch and language checks | Metadata | [Store browse service](https://api.steampowered.com/IStoreBrowseService/GetItems/v1/) |
| Review activity | Aggregate counts and query timestamps | [Review service](https://partner.steamgames.com/doc/webapi/IUserReviewsService) |
| Top 100 revenue rankings | First 105 weeks and next 100 weeks | [Weekly chart service](https://api.steampowered.com/IStoreTopSellersService/GetWeeklyTopSellers/v1/) |

The service routes require query parameters. See common.py, freeze.py and collect.py for the requests. Queries are read-only. Each chart row retains rank and app ID. App ID zero indicates a row without an identified app. No consumer profiles or direct buyer identifiers were collected for the analysis.
