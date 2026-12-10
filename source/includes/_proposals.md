# Proposals

A proposal compares an investor's current portfolio (`target`) with a recommended one and a benchmark over a date
range, and returns everything the app builds the proposal report from, as JSON. No report and no PDF are made.

Creating a proposal answers `202 Accepted` with its id right away. The analytics run in the background, and the
proposal moves from `pending` through `processing` to `complete` or `failed`. Read it with
[`GET /proposals/<id>/`](#get-proposal-by-id) until it is one of the last two; analytics usually take under a minute.

- Every call [acts for an advisor](#acting-for-an-advisor): an API user sends `advisor_id`.
- The app's rules apply unchanged: proposals must be enabled for the firm and for the advisor, and the investor, the
  accounts, the models, the securities and the template are those the advisor sees.
- Scopes: `read` to list and get, `write` to create.
- Creating a proposal also counts against the compute limit of 1,000 calls per hour per API user that
  [analytics](#analytics) and [returns](#returns) share, on top of the [rate limits](#rate-limits).

## Proposal object definition

> Proposal Object, while pending, processing or failed

```shell
{
    "id": 120455,
    "status": "failed",
    "investor": 50211,
    "target_label": "Current portfolio",
    "recommended_label": "Balanced 60/40",
    "benchmark_label": "SPY",
    "start": "2021-01-01",
    "end": "2025-11-30",
    "starting_value": 250000.0,
    "template": 4127,
    "reason": "non_overlapping_returns",
    "error": "The portfolios' return histories do not overlap in the selected period.",
    "created": "2026-12-01T16:20:31Z",
    "modified": "2026-12-01T16:20:58Z"
}
```

> Proposal Object, once complete

```shell
{
    "id": 120455,
    "status": "complete",
    "investor": 50211,
    "reason": null,
    "error": null,
    "source": "proposal",
    "start": "2021-01-01",
    "end": "2025-11-30",
    "constrained_start": "2021-01-31",
    "constrained_end": "2025-11-30",
    "returns_date_constraints": {…},
    "starting_value": 250000.0,
    "yearly_withdrawal_rate": 0.0,
    "target": {"id": 30163, "name": "Joint brokerage", "investor": 50211, "positions": [...], "risk": {...}, …},
    "target_label": "Current portfolio",
    "target_management_fee": 0.01,
    "target_rebalance_period": "",
    "target_breakdown": false,
    "target_analytics": {"summary": {...}, "returns": {"monthly": [...], "yearly": [...]}, "cumulatives": [...], "burndown": {...}, …},
    "recommended": {…},
    "recommended_label": "Balanced 60/40",
    "recommended_management_fee": 0.0075,
    "recommended_rebalance_period": "quarterly",
    "recommended_total_value": 250000.0,
    "recommended_with_percentages": true,
    "recommended_analytics": {…},
    "benchmark": {…},
    "benchmark_label": "SPY",
    "benchmark_management_fee": 0.0,
    "benchmark_rebalance_period": "",
    "benchmark_total_value": 250000.0,
    "benchmark_with_percentages": true,
    "benchmark_analytics": {…},
    "portfolio_strategy_model_flags": {"target": false, "recommended": true},
    "document_list": [...],
    "disclosure": "<p>…</p>",
    "template": {...Template Object},
    "created": "2026-12-01T16:20:31Z",
    "modified": "2026-12-01T16:21:12Z"
}
```

| Name                          | Type     | Description                                                                                   |
|-------------------------------|----------|-----------------------------------------------------------------------------------------------|
| id                            | int      | Proposal id                                                                                   |
| status                        | string   | `pending`, `processing`, `complete` or `failed`                                               |
| investor                      | int      | Id of the investor or prospect it was made for                                                |
| target_label, recommended_label, benchmark_label | string | Names of the three portfolios                                         |
| start, end                    | date     | The analysis period asked for                                                                 |
| starting_value                | number   | Starting dollar value                                                                         |
| template                      | int      | Id of its [template](#templates); once complete, the whole [template object](#template-object-definition) with its effective content |
| reason                        | string   | When failed, a code: `non_overlapping_returns`, `partial_analytics`, `processing_error`, …    |
| error                         | string   | When failed, why, in words an advisor can act on                                              |
| created, modified             | datetime | When it was created and last changed                                                          |

Once `complete`, the proposal also holds, for each of `target`, `recommended` and `benchmark`: the portfolio with its
positions and scores, its `_analytics` (the same `summary`, `returns`, `cumulatives` and `burndown` as
[Analytics](#analytics)), `_management_fee` and `_rebalance_period`; `recommended_total_value` and
`benchmark_total_value` (there is no `target_total_value`); plus `constrained_start` and
`constrained_end` (the period the return histories allow), `returns_date_constraints`, `target_breakdown` (a boolean),
`portfolio_strategy_model_flags`, `document_list`, `disclosure` and `source`. Nested investors are reduced to their id.

A failed proposal is not retried: create a new one.

### Errors

| Status | When                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------|
| 400    | A field is invalid (see the [request parameters](#create-proposal)); `start` is in the future or not before `end`; a portfolio has more than 300 items; a holding names no visible security (one error under `securities` lists every unknown ticker and CUSIP); an account is not the investor's or their household's; the template is not a proposal template of the firm, or the firm has no published proposal template; see also [acting for an advisor](#acting-for-an-advisor) |
| 403    | Proposals are not enabled for the firm or the advisor; see also [acting for an advisor](#acting-for-an-advisor) |
| 404    | The proposal, or the `investor` (on create or as a filter), does not exist or is not visible to the advisor |
| 429    | Too many calls in a short time, or creates over the compute limit; retry after the `Retry-After` seconds |

## List proposals

> List an investor's complete proposals

```shell
curl "https://backend.stratifi.com/api/v1/proposals/?investor=50211&status=complete&advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "count": 4,
    "next": null,
    "previous": null,
    "total_pages": 1,
    "results": [
        {...Proposal Object, as while pending},
        …
    ]
}
```

-request-type: GET

-request-url: `/proposals/`

Lists show each proposal without its portfolios and analytics, in the shape it has while pending. [IPS documents](#investment-policy-statements)
are not proposals and are not listed.

**Filtering Fields**

| Name                          | Type     | Description                                                                          |
|-------------------------------|----------|--------------------------------------------------------------------------------------|
| advisor_id                    | int      | API users: the advisor acted for                                                     |
| investor                      | int      | Only the proposals of this investor or prospect: made for them through the API, on their accounts, or reported to them in the app. An investor the advisor does not see answers `404` |
| status                        | string   | One or more of `pending`, `processing`, `complete` and `failed`, comma separated     |
| created_after, created_before | datetime | Created at or after / at or before (ISO 8601)                                        |
| ordering                      | string   | `id`, `created` or `modified`; prefix `-` for descending. Default `-id` (newest first) |

## Get proposal by id

> Poll a proposal until it is complete or failed

```shell
curl "https://backend.stratifi.com/api/v1/proposals/120455/?advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/proposals/<id>/`

**Response:** the [proposal object](#proposal-object-definition): only where it is (and why, when failed) until it is
complete, then everything the proposal report is built from. Poll every few seconds, and stop at `complete` or
`failed`.

## Create proposal

> Create a proposal for an investor

```shell
curl -X POST "https://backend.stratifi.com/api/v1/proposals/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{
    "advisor_id": 2178,
    "investor": 50211,
    "target": [
        {"type": "account", "id": 30163},
        {"type": "account", "id": 30164}
    ],
    "recommended": [
        {"type": "security", "ticker": "VTI", "weight": 60},
        {"type": "security", "cusip": "921937835", "weight": 40}
    ],
    "benchmark": [{"type": "security", "ticker": "AOR", "weight": 100}],
    "start": "2021-01-01",
    "starting_value": 250000,
    "recommended_management_fee": 0.0075,
    "recommended_rebalance_period": "quarterly"
  }'
```

```shell
HTTP/1.1 202 Accepted

{"id": 120455, "status": "pending"}
```

-request-type: POST

-request-url: `/proposals/`

**Request Parameters**

| Parameter                     | Type        |                                                                                      |
|-------------------------------|-------------|--------------------------------------------------------------------------------------|
| investor                      | int         | Required. Id of the investor or prospect the proposal is for                         |
| target                        | item list   | Required. The current portfolio, 1 to 300 items                                      |
| recommended                   | item list   | Optional. The recommended portfolio, 1 to 300 items                                  |
| benchmark                     | item list   | Optional. The benchmark, 1 to 300 items; `SPY` when none is sent                     |
| start                         | date        | Required. First day of the analysis; not in the future, and before `end`             |
| end                           | date        | Optional. Last day of the analysis; the end of last month by default                 |
| starting_value                | number      | Required. Starting dollar value, greater than `0`                                    |
| yearly_withdrawal_rate        | number      | Optional. Yearly withdrawal for the burndown, as a decimal fraction from `0` to `1` (`0.04` is 4%). Defaults to `0`: no withdrawal |
| target_management_fee, recommended_management_fee, benchmark_management_fee | number | Optional. Annual fee, as a decimal fraction from `0` to `1` (`0.01` is 1%). Defaults to `0` |
| target_rebalance_period, recommended_rebalance_period, benchmark_rebalance_period | string | Optional. `daily`, `monthly`, `quarterly`, `semi-annually` or `yearly`; empty for buy and hold |
| template                      | int         | Optional. Id of a proposal [template](#templates) of the firm; the firm's default proposal template when none is sent |

Each item of `target`, `recommended` and `benchmark`:

| Field  | Type   |                                                                                              |
|--------|--------|----------------------------------------------------------------------------------------------|
| type   | string | Required. `account`, `model_portfolio` or `security`                                         |
| id     | int    | The StratiFi id of the account, model or security, as the v1 lists return it                 |
| ticker | string | A security by ticker, instead of `id`                                                        |
| cusip  | string | A security by CUSIP, instead of `id`                                                         |
| weight | number | Optional. Percent of the portfolio, `0` to `100`, at most two decimals                       |
| amount | number | Optional. Dollar amount; without weights, the weights come from the amounts                  |

Name each item with exactly one of `id`, `ticker` or `cusip`; only a security can be named by ticker or CUSIP. Accounts
must belong to the investor or to the investor's household.

**Response:** `202 Accepted` with the proposal's `id` and `status` (`pending`). Then [poll it](#get-proposal-by-id).
