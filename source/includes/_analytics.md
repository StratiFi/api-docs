# Analytics

The analytics of a security, of a portfolio (an account, a model, a household or an investor), or of holdings you send
that are not saved in StratiFi: summary risk and return metrics against a benchmark, monthly and yearly returns,
cumulative values and a withdrawal (burndown) projection over a date range. Every resource answers
`GET .../analytics/` with the same query parameters and the same response; `POST /analytics/` takes holdings in the
body and answers the same way.

- A security and a portfolio are found as in [Returns](#returns): a security by ticker or cusip, a portfolio by id,
  and only what you can see. A household or an investor combines the accounts its aggregated PRISM score covers into
  one portfolio.
- Analytics are computed when you ask and never stored. A call with the same holdings and the same parameters within
  24 hours returns the same result.
- Who can call: an advisor's token, or an API user's token, with the `read` scope. `POST /analytics/` changes nothing,
  so it also needs only `read`. No `advisor_id` is needed.
- Analytics and [returns](#returns) calls also share a compute limit of 1,000 calls per hour per API user, on top of
  the [rate limits](#rate-limits) every call counts against.

> Analytics Object

```shell
{
    "identifier": {"type": "account", "id": 30163},
    "start": "2023-01-01",
    "end": "2025-12-31",
    "benchmark": {"ticker": "SPY", "cusip": "78462F103"},
    "data": {
        "summary": {
            "annualized_return": 0.0841,
            "annualized_volatility": 0.1392,
            "cumulative_return": 0.2742,
            "cumulative_value": 12742.1,
            "sharpe_ratio": 0.61,
            "upside_capture": 0.93,
            "downside_capture": 0.88,
            "max_drawdown": {
                "value": 0.1094,
                "duration": 4,
                "start_date": "2023-07-31",
                "end_date": "2023-10-31",
                "worst_date": "2023-10-31"
            },
            "drawdown": [["2023-01-31", 0.0], ["2023-02-28", -0.0213], …],
            "one_year_annualized_return": 0.1102,
            "three_year_annualized_return": 0.0841,
            "five_year_annualized_return": null,
            …
        },
        "returns": {
            "monthly": [["2023-01-31", 0.0412], ["2023-02-28", -0.0213], …],
            "yearly": [["2023-12-31", 0.1534], ["2024-12-31", 0.0611], ["2025-12-31", 0.0402]]
        },
        "cumulatives": [
            {"date": "2023-01-01", "value": 10000.0, "change": 0.0},
            {"date": "2023-01-31", "value": 10412.0, "change": 0.0412},
            …
        ],
        "burndown": {
            "burndown_amount": 10000.0,
            "burndown_rate": 41.6667,
            "bull_bear_longevity": 370,
            "bull_bear_returns": [10320.18, …],
            "bear_bull_longevity": 362,
            "bear_bull_returns": [10169.1, …]
        }
    }
}
```

| Name                | Type   | Description                                                                                                         |
|---------------------|--------|---------------------------------------------------------------------------------------------------------------------|
| identifier          | object | What was analyzed: as in [Returns](#returns), or `{"type": "holdings", "holdings": [{"ticker", "cusip", "weight"}]}` for `POST /analytics/` |
| start               | date   | First date of the analysis                                                                                          |
| end                 | date   | Last date of the analysis                                                                                           |
| benchmark           | object | `ticker` and `cusip` of the benchmark security                                                                      |
| data.summary        | object | Risk and return metrics, as decimal fractions (`0.0841` is 8.41%): annualized and cumulative returns over 1, 3, 5 and 10 years, volatility, Sharpe ratio, upside and downside capture against the benchmark, drawdown series and maximum drawdown. A metric the history is too short for is `null` |
| data.returns        | object | `monthly` and `yearly` series of `[date, return]` pairs, oldest first; a return is `null` on a gap                  |
| data.cumulatives    | array  | Value (from `starting_value`) and cumulative change on each date, starting on `start`                               |
| data.burndown       | object | How long the portfolio lasts with the yearly withdrawal in a bull-then-bear and a bear-then-bull market, in months, with the value path of each |

### Query Parameters

The same parameters go in the query string of `GET .../analytics/` and in the body of `POST /analytics/`.

| Parameter              | Description                                                                                                         |
|------------------------|---------------------------------------------------------------------------------------------------------------------|
| start                  | First date (`YYYY-MM-DD`). Defaults to the start of the PRISM analysis window                                       |
| end                    | Last date (`YYYY-MM-DD`). Defaults to the end of the PRISM analysis window                                          |
| benchmark_ticker       | Ticker of the benchmark. Defaults to `SPY` when no benchmark is named                                               |
| benchmark_cusip        | CUSIP of the benchmark, instead of `benchmark_ticker`. Send one or the other, not both                              |
| rebalance_period       | How often the holdings go back to their weights: `daily`, `monthly`, `quarterly`, `semi-annually` or `yearly`. Left out, the holdings drift with the market (buy and hold) |
| starting_value         | Starting value for the cumulative values and the burndown. Defaults to `10000`                                      |
| yearly_withdrawal_rate | Yearly withdrawal for the burndown, as a decimal fraction of the starting value, `0` to `1`. Defaults to `0.05`     |
| management_fee         | Portfolios and holdings only. Annual fee deducted from the returns, as a decimal fraction (`0.01` is 1%). Defaults to `0` |

There is no `frequency`: monthly and yearly returns are always returned.

### Errors

| Status | When                                                                                                        |
|--------|-------------------------------------------------------------------------------------------------------------|
| 400    | A parameter is invalid, `start` is after `end`, both benchmark parameters are sent, or a benchmark or holding names a security that is not found or not visible (the error lists every such name) |
| 403    | The token lacks the `read` scope                                                                            |
| 404    | The security or portfolio does not exist or is not visible                                                  |
| 422    | The portfolio holds no positions with a value, or the holdings cannot be analyzed (for example, their return histories do not overlap); the message says why |
| 429    | Too many calls in a short time; retry after the `Retry-After` seconds                                       |
| 502    | The analytics service is unavailable; retry later                                                           |

## Get security analytics

> Get security analytics

```shell
curl "https://backend.stratifi.com/api/v1/securities/ticker/VFIAX/analytics/?start=2023-01-01&benchmark_ticker=AGG" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/securities/ticker/<ticker>/analytics/` or `/securities/cusip/<cusip>/analytics/`

A security takes no `management_fee`.

## Get account analytics

> Get account analytics

```shell
curl "https://backend.stratifi.com/api/v1/accounts/30163/analytics/?rebalance_period=quarterly&management_fee=0.01" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/accounts/<id>/analytics/`

## Get model analytics

-request-type: GET

-request-url: `/models/<id>/analytics/`

## Get household analytics

-request-type: GET

-request-url: `/households/<id>/analytics/`

## Get investor analytics

-request-type: GET

-request-url: `/investors/<id>/analytics/`

## Analyze holdings

> Analyze holdings that are not saved in StratiFi

```shell
curl -X POST "https://backend.stratifi.com/api/v1/analytics/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{
    "holdings": [
        {"ticker": "VTI", "weight": 60},
        {"cusip": "921937835", "weight": 40}
    ],
    "start": "2023-01-01",
    "benchmark_ticker": "AOR",
    "rebalance_period": "quarterly"
  }'
```

```shell
{
    "identifier": {
        "type": "holdings",
        "holdings": [
            {"ticker": "VTI", "cusip": "922908769", "weight": 60.0},
            {"ticker": "BND", "cusip": "921937835", "weight": 40.0}
        ]
    },
    "start": "2023-01-01",
    "end": "2025-12-31",
    "benchmark": {"ticker": "AOR", "cusip": "464289859"},
    "data": {...}
}
```

-request-type: POST

-request-url: `/analytics/`

The holdings are analyzed and never stored. The body takes the query parameters above and:

| Parameter | Type        |                                                                                                           |
|-----------|-------------|-----------------------------------------------------------------------------------------------------------|
| holdings  | object list | Required. 1 to 1,000 holdings, each with exactly one of `ticker` or `cusip`, and a `weight`                |
| ticker    | string      | Ticker of the security, any case                                                                          |
| cusip     | string      | CUSIP of the security, instead of `ticker`. A CUSIP shared by more than one security is rejected: name it by ticker |
| weight    | number      | Weight in percent (`25` is 25%), greater than `0`. The weights must add up to `100` (within `0.01`)       |

**Response:** an [analytics object](#analytics) whose `identifier` lists the holdings with both their ticker and cusip.
