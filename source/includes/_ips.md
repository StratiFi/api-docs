# Investment Policy Statements

An Investment Policy Statement (IPS) records an investor's current accounts, the recommended models, the investment
objectives it states and the investor's risk tolerance, as the app's IPS editor shows them. It is returned as JSON; no
report and no PDF are made.

Creating an IPS is synchronous and answers `201` with the IPS: it runs no analytics, and copies the positions of the
target accounts and recommended models as they are when it is made.

- Every call [acts for an advisor](#acting-for-an-advisor): an API user sends `advisor_id`.
- The app's rules apply unchanged: IPS documents must be enabled for the firm and for the advisor, and the investor,
  the accounts, the models, the securities and the template are those the advisor sees. You see the IPS documents made
  by the advisors the advisor sees, and those reported to their investors.
- Scopes: `read` to list and get, `write` to create.

## IPS object definition

> IPS Object

```shell
{
    "id": 7342,
    "proposal": 120502,
    "investor": 50211,
    "risk_tolerance": {"scores": {"overall": 6.2, …}, "media": {…}},
    "ips_investment_objective": "Growth and income",
    "ips_account_objectives": {"30163": "Growth", "30164": "Income"},
    "target_label": "Current portfolio",
    "recommended_label": "Balanced 60/40",
    "benchmark_label": "SPY",
    "target": {…},
    "recommended": {…},
    "benchmark": {…},
    "start": "2021-01-01",
    "end": "2025-11-30",
    "starting_value": 250000.0,
    "yearly_withdrawal_rate": 0.05,
    "target_management_fee": 0.01,
    "recommended_management_fee": 0.0075,
    "benchmark_management_fee": null,
    "target_rebalance_period": "",
    "recommended_rebalance_period": "quarterly",
    "benchmark_rebalance_period": "",
    "portfolio_strategy_model_flags": {"target": false, "recommended": true},
    "document_list": [...],
    "target_snapshots": [
        {
            "id": 99120,
            "name": "Joint brokerage",
            "display_name": "Joint brokerage (…4821)",
            "value": 162400.5,
            "positions": [...],
            "prism_score_summary": {...},
            "target_score_summary": {...}
        },
        …
    ],
    "recommended_snapshots": [...],
    "template": {...Template Object},
    "created": "2026-12-02T10:05:44Z",
    "modified": "2026-12-02T10:05:44Z"
}
```

| Name                     | Type        | Description                                                                                  |
|--------------------------|-------------|----------------------------------------------------------------------------------------------|
| id                       | int         | IPS id                                                                                       |
| proposal                 | int         | Id of the proposal row the IPS is built on. It is not a [proposal](#proposals) and is not listed there |
| investor                 | int         | Id of the investor or prospect it was made for                                               |
| risk_tolerance           | object      | The investor's aggregated tolerance: `scores` ([Scores Factors](#scores-factors)) and `media` ([Scores Media](#scores-media)); `{}` when the investor has no tolerance score |
| ips_investment_objective | string      | The investment objective the IPS states for the investor; `null` when it follows the investor's current objective |
| ips_account_objectives   | object      | The objective the IPS states per target account, keyed by account id                         |
| target_label, recommended_label, benchmark_label | string | Names of the portfolios                                              |
| target, recommended, benchmark | object | The portfolios it was made from; nested investors are reduced to their id                |
| start, end, starting_value, yearly_withdrawal_rate | | As sent on create                                                         |
| target_management_fee, recommended_management_fee, benchmark_management_fee | number | As sent on create                   |
| target_rebalance_period, recommended_rebalance_period, benchmark_rebalance_period | string | As sent on create             |
| portfolio_strategy_model_flags | object | Whether each portfolio is a strategy model                                              |
| document_list            | object list | The documents attached to its models                                                         |
| target_snapshots         | object list | One copy per target account, with its positions and scores when the IPS was made             |
| recommended_snapshots    | object list | One copy per recommended model, with its positions and scores when the IPS was made          |
| template                 | object      | The [template object](#template-object-definition), with its effective content               |
| created, modified        | datetime    | When it was created and last changed                                                         |

### Errors

| Status | When                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------|
| 400    | A field is invalid; a holding names no visible security; an account is not the investor's or their household's; `ips_account_objectives` names an account that is not a target account; the template is not an IPS template of the firm, or the firm has no published IPS template; see also [acting for an advisor](#acting-for-an-advisor) |
| 403    | IPS documents are not enabled for the firm or the advisor; see also [acting for an advisor](#acting-for-an-advisor) |
| 404    | The IPS, or the `investor` (on create or as a filter), does not exist or is not visible to the advisor  |

## List IPS documents

> List an investor's IPS documents

```shell
curl "https://backend.stratifi.com/api/v1/ips/?investor=50211&advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "count": 1,
    "next": null,
    "previous": null,
    "total_pages": 1,
    "results": [
        {
            "id": 7342,
            "proposal": 120502,
            "investor": 50211,
            "target_label": "Current portfolio",
            "recommended_label": "Balanced 60/40",
            "template": 4140,
            "created": "2026-12-02T10:05:44Z",
            "modified": "2026-12-02T10:05:44Z"
        }
    ]
}
```

-request-type: GET

-request-url: `/ips/`

Lists show each IPS without its portfolios and snapshots; `template` is its id.

**Filtering Fields**

| Name                          | Type     | Description                                                                          |
|-------------------------------|----------|--------------------------------------------------------------------------------------|
| advisor_id                    | int      | API users: the advisor acted for                                                     |
| investor                      | int      | Only the IPS documents of this investor or prospect: made for them through the API, on their accounts, or reported to them in the app. An investor the advisor does not see answers `404` |
| created_after, created_before | datetime | Created at or after / at or before (ISO 8601)                                        |
| ordering                      | string   | `id`, `created` or `modified`; prefix `-` for descending. Default `-id` (newest first) |

## Get IPS by id

-request-type: GET

-request-url: `/ips/<id>/`

**Response:** the [IPS object](#ips-object-definition).

## Create IPS

> Create an IPS for an investor

```shell
curl -X POST "https://backend.stratifi.com/api/v1/ips/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{
    "advisor_id": 2178,
    "investor": 50211,
    "target": [
        {"type": "account", "id": 30163},
        {"type": "account", "id": 30164}
    ],
    "recommended": [{"type": "model_portfolio", "id": 8812}],
    "start": "2021-01-01",
    "starting_value": 250000,
    "template": 4140,
    "ips_investment_objective": "Growth and income",
    "ips_account_objectives": {"30163": "Growth", "30164": "Income"}
  }'
```

```shell
HTTP/1.1 201 Created

{...IPS Object}
```

-request-type: POST

-request-url: `/ips/`

Takes the same fields as [creating a proposal](#create-proposal), with an IPS template, plus:

| Parameter                | Type   |                                                                                               |
|--------------------------|--------|-----------------------------------------------------------------------------------------------|
| template                 | int    | Optional. Id of an IPS [template](#templates) of the firm; the firm's default IPS template when none is sent |
| ips_investment_objective | string | Optional. The investment objective the IPS states for the investor, at most 255 characters. Without it the IPS follows the investor's current objective |
| ips_account_objectives   | object | Optional. The objective the IPS states for each target account, keyed by account id. Accounts left out follow their current objective |

Snapshots are taken of the accounts in `target` and the models in `recommended`.

**Response:** `201 Created` with the new [IPS object](#ips-object-definition).
