# Securities

Look a security up by ticker or by cusip; the lookup ignores case. Market securities are read-only; your firm's [custom securities](#custom-securities) can also be listed, created and updated. You only find the securities you can see in the StratiFi app:

- every market security, and public or company-wide custom securities;
- with an advisor's token, the custom securities and SMAs the advisor's firm shares with them;
- with an integration token, the custom securities of the firms the integration serves.

A custom security you cannot see answers `404`, the same as an unknown symbol.

> Security Object

```shell
{
    "id": 10423,
    "ticker": "VFIAX",
    "cusip": "922908710",
    "isin": "US9229087104",
    "figi": "BBG000BHTMY7",
    "ticker_name": "Vanguard 500 Index Admiral",
    "description": "Tracks the S&P 500 index.",
    "type": "Equity",
    "subtype": "US",
    "sector": "Large Cap",
    "security_type": "Mutual Fund",
    "share_class": "Admiral",
    "is_retirement": false,
    "fund_family": "Vanguard",
    "is_custom": false,
    "is_sma": false,
    "expense_ratio": 0.0004,
    "expense_ratio_updated_at": "2026-09-01T06:00:00Z",
    "distribution_yield": 0.0125,
    "distribution_yield_updated_at": "2026-09-01T06:00:00Z",
    "management_fee": null,
    "minimum_purchase_amount": 3000.0,
    "beta": 1.0,
    "marketcap": null,
    "price_to_book": null,
    "prism_score": {
        "concentrated": 10,
        "overall": 9.3,
        "tail": 9,
        "correlation": 6,
        "volatility": 10,
        "upside_capture_ratio": 1.33886097996,
        "downside_capture_ratio": 0.863528362089
    },
    "created": "2019-04-02T17:21:05Z",
    "modified": "2026-10-01T06:00:00Z"
}
```

| Name                               | Type     | Description                                                                         |
|------------------------------------|----------|-------------------------------------------------------------------------------------|
| id                                 | int      | Security ID                                                                         |
| ticker                             | string   | Asset symbol                                                                        |
| cusip                              | string   | Asset cusip                                                                         |
| isin                               | string   | ISIN identifier                                                                     |
| figi                               | string   | OpenFIGI identifier confirmed when the security was classified                      |
| ticker_name                        | string   | Asset name                                                                          |
| description                        | string   | Long description; `""` when unknown                                                |
| type                               | string   | Asset type                                                                          |
| subtype                            | string   | Asset subtype                                                                       |
| sector                             | string   | Asset sector                                                                        |
| security_type                      | string   | Security type                                                                       |
| share_class                        | string   | Share class; `""` when unknown                                                     |
| is_retirement                      | bool     | The share class is a retirement share class                                         |
| fund_family                        | string   | Fund family name, `null` when unknown                                               |
| is_custom                          | bool     | Custom security created by a firm                                                   |
| is_sma                             | bool     | Represents a separately managed account                                             |
| expense_ratio                      | number   | Expense ratio as a decimal fraction (`0.0004` is 0.04%)                             |
| expense_ratio_updated_at           | datetime | When the expense ratio last changed, `null` if it never did                         |
| distribution_yield                 | number   | Distribution yield as a decimal fraction                                            |
| distribution_yield_updated_at      | datetime | When the distribution yield last changed, `null` if it never did                    |
| management_fee                     | number   | Management fee as a decimal fraction                                                |
| minimum_purchase_amount            | number   | Minimum initial investment                                                          |
| beta                               | number   | Beta                                                                                |
| marketcap                          | int      | Market capitalization                                                               |
| price_to_book                      | number   | Price to book ratio                                                                 |
| prism_score                        | object   | PRISM score summary, `null` while the security is unscored                          |
| prism_score.overall                | float    | Overall risk score                                                                  |
| prism_score.concentrated           | float    | Concentrated risk score                                                             |
| prism_score.tail                   | float    | Tail risk score                                                                     |
| prism_score.volatility             | float    | Volatility risk score                                                               |
| prism_score.correlation            | float    | Correlation risk score                                                              |
| prism_score.downside_capture_ratio | float    | Asset downside capture vs the market                                                |
| prism_score.upside_capture_ratio   | float    | Asset upside capture vs the market                                                  |
| created                            | datetime | When the security was added to StratiFi                                             |
| modified                           | datetime | When the security was last changed                                                  |

## Get security by ticker

> Get security by ticker

```shell
curl "https://backend.stratifi.com/api/v1/securities/ticker/GOOGL" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/securities/ticker/<ticker>`

## Get security by cusip

> Get security by cusip

```shell
curl "https://backend.stratifi.com/api/v1/securities/cusip/02079K305" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/securities/cusip/<cusip>`

## Custom Securities

Custom securities are the securities your firm creates in StratiFi, such as a private fund or a firm strategy. Through the API you can list them, create one, update its basic info, set its returns and set its underlying holdings.

The rules are the StratiFi app's:

- a manager manages every custom security of the firm;
- any other advisor reaches them only when the firm allows advisors to manage custom securities, and can update only the ones they created;
- every write needs the `write` scope;
- an integration token acts as an advisor: send `advisor_id` (in the body of a write, in the query string of a list). It must name an advisor of a firm the token can write to; otherwise the request answers `404`.

A request outside these rules answers `403`, and so does an update to a market security or an SMA. Another firm's custom security answers `404`, like an unknown symbol.

### List custom securities

> List custom securities

```shell
curl "https://backend.stratifi.com/api/v1/securities/custom/" \
  -H "Authorization: Bearer {{ access-token }}"

{
  "count": 1,
  "next": null,
  "previous": null,
  "results": [
    {
      "id": 51234,
      "ticker": "CX_HRDI",
      "ticker_name": "Harbor Diversified",
      "is_custom": true,
      …
    }
  ]
}
```

-request-type: GET

-request-url: `/securities/custom/`

Your firm's custom securities, newest first, as the app's Custom Securities page lists them. Each result is a [security object](#securities).

| Parameter  | Type | Description                                                |
|------------|------|------------------------------------------------------------|
| advisor_id | int  | Integration tokens only: the advisor to act as. Required for them |
| page       | int  | Page number                                                |

### Create a custom security

> Create a custom security

```shell
curl -X POST "https://backend.stratifi.com/api/v1/securities/custom/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{
    "ticker": "HRDI",
    "ticker_name": "Harbor Diversified",
    "cusip": "123456789",
    "type": "Equity",
    "subtype": "US",
    "sector": "Large Cap",
    "expense_ratio": 0.0075,
    "management_fee": 0.005,
    "description": "A firm strategy"
  }'

{
  "id": 51234,
  "ticker": "CX_HRDI",
  "ticker_name": "Harbor Diversified",
  "type": "Equity",
  "subtype": "US",
  "sector": "Large Cap",
  "is_custom": true,
  …
}
```

-request-type: POST

-request-url: `/securities/custom/`

| Parameter      | Type   |          | Description |
|----------------|--------|----------|-------------|
| ticker         | string | Required | Ticker. StratiFi adds your firm's custom prefix (`HRDI` is saved as `CX_HRDI`); a ticker your firm already has answers `400`. It cannot change later |
| ticker_name    | string | Optional | Name |
| cusip          | string | Optional | CUSIP |
| type           | string | Optional | Type name, as the security object shows it (`Equity`); case is ignored |
| subtype        | string | Optional | Subtype name (`US`) |
| sector         | string | Optional | Sector name (`Large Cap`) |
| expense_ratio  | number | Optional | Decimal fraction (`0.0075` is 0.75%) |
| management_fee | number | Optional | Decimal fraction |
| description    | string | Optional | Long description |
| advisor_id     | int    | Integration tokens only | The advisor to act as |

**Response:** `201` with the new [security object](#securities). A field that fails validation answers `400` and names the field, for example an unknown type name.

### Update a custom security

> Update a custom security

```shell
curl -X PATCH "https://backend.stratifi.com/api/v1/securities/ticker/CX_HRDI/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{"ticker_name": "Harbor Diversified II", "management_fee": 0.006}'
```

-request-type: PATCH

-request-url: `/securities/ticker/<ticker>/` or `/securities/cusip/<cusip>/`

Only the fields you send change. The fields are the ones of [create](#create-a-custom-security); sending a different `ticker` answers `400`, since a ticker cannot change.

**Response:** `200` with the updated [security object](#securities).

### Set custom security returns

> Replace the whole series

```shell
curl -X POST "https://backend.stratifi.com/api/v1/securities/ticker/CX_HRDI/returns/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{
    "frequency": "monthly",
    "type": "returns",
    "format": "decimal",
    "returns": [
      {"date": "2024-01-31", "value": 0.012},
      {"date": "2024-02-29", "value": -0.004}
    ]
  }'

{
  "id": 9012,
  "mode": "replace",
  "status": "pending",
  "frequency": "monthly",
  "type": "returns",
  "format": "decimal",
  "created": "2026-12-23T18:30:00Z",
  "decided_at": null,
  "last_return_date": null,
  "messages": []
}
```

> Add or correct dates

```shell
curl -X POST "https://backend.stratifi.com/api/v1/securities/ticker/CX_HRDI/returns/append/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{"frequency": "monthly", "type": "returns", "format": "decimal", "returns": [{"date": "2024-03-31", "value": 0.021}]}'
```

-request-type: POST

-request-url: `/securities/{ticker|cusip}/<value>/returns/` (replace) or `/securities/{ticker|cusip}/<value>/returns/append/` (append)

There are two ways to set returns, and you choose one by the URL:

- **Replace** (`.../returns/`): the series you send becomes the security's whole series. **Published dates you leave out are deleted.** To keep the history, send it all.
- **Append** (`.../returns/append/`): the dates you send are added, and a date already there is overwritten. No date is deleted.

| Parameter     | Type   |          | Description |
|---------------|--------|----------|-------------|
| frequency     | string | Required | `daily` or `monthly` |
| type          | string | Required | `returns` (period returns) or `prices` |
| format        | string | Required for returns | `decimal` (`0.012`) or `percentage` (`1.2`) |
| interpolation | string | Optional | `resample`, `beta` or `synthetic`: how a monthly or gappy series is filled to daily, as on the upload page |
| returns       | list   | Required | One `{"date": "YYYY-MM-DD", "value": number}` per date; each date once |
| advisor_id    | int    | Integration tokens only | The advisor to act as |

The upload goes through the same flow as the StratiFi upload page, with its checks and rules (see [Custom Securities](#custom-securities)). At a firm that reviews returns, only users granted Bulk Update Returns can upload, and the upload waits for a manager to approve it. The review screen does not list the dates a replace deletes: check the series before you send it.

**Response:** `202` with the upload. It is processed in the background; follow it with [Get a returns upload](#get-a-returns-upload). A bad row answers `400` and names the row, for example `returns[1].date`, or "Row 3 repeats the date 2024-01-31 of row 1". Another upload of the same security still in progress also answers `400`.

### Get a returns upload

> Get a returns upload

```shell
curl "https://backend.stratifi.com/api/v1/securities/ticker/CX_HRDI/returns/uploads/9012/" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/securities/{ticker|cusip}/<value>/returns/uploads/<id>/`

Where an upload is. Only uploads made at your firm are found.

| Field            | Description |
|------------------|-------------|
| id               | The upload id |
| mode             | `replace` or `append` |
| status           | `pending` and `processing` while it is processed; `draft` while it waits for review; `approved`, then `published`, once approved; `processed` when published without review; `rejected` or `failed` otherwise |
| frequency, type, format | As sent |
| created          | When it was sent |
| decided_at       | When a reviewer approved or rejected it |
| last_return_date | The last date of the series it publishes |
| messages         | Warnings and errors from processing, each with a `code` and a `type` (`warning` or `error`) |

Once the upload is `published` or `processed`, read the series with [Get security returns](#get-security-returns).

### Get custom security holdings

> Get custom security holdings

```shell
curl "https://backend.stratifi.com/api/v1/securities/ticker/CX_ABC_HRDI/holdings/" \
  -H "Authorization: Bearer {{ access-token }}"

{
  "holdings": [
    {"ticker": "MSFT", "cusip": "594918104", "name": "Microsoft Corp", "weight": "60.0000"},
    {"ticker": "AAPL", "cusip": "037833100", "name": "Apple Inc", "weight": "40.0000"}
  ]
}
```

-request-type: GET

-request-url: `/securities/ticker/<ticker>/holdings/` or `/securities/cusip/<cusip>/holdings/`

The security's underlying holdings, largest first. `weight` is a percent of the security (`40` is 40%). A security without holdings answers an empty list.

### Set custom security holdings

> Set custom security holdings

```shell
curl -X PUT "https://backend.stratifi.com/api/v1/securities/ticker/CX_ABC_HRDI/holdings/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{
    "holdings": [
      {"ticker": "MSFT", "weight": 60},
      {"cusip": "037833100", "weight": 40}
    ]
  }'
```

-request-type: PUT

-request-url: `/securities/ticker/<ticker>/holdings/` or `/securities/cusip/<cusip>/holdings/`

The holdings you send replace **all** the security's holdings: a holding you leave out is removed. StratiFi then recomputes the security's PRISM score, as it does for an upload in the app.

| Parameter  | Type   |          | Description |
|------------|--------|----------|-------------|
| holdings   | list   | Required | At least one row |
| ticker     | string | One of ticker or cusip | Ticker of the holding |
| cusip      | string | One of ticker or cusip | CUSIP of the holding. Sent with a ticker, both must name the same security |
| weight     | number | Required | Percent of the security (`40` is 40%). The weights must add up to 100%, within 1 point |
| advisor_id | int    | Integration tokens only | The advisor to act as |

Each row must name exactly one security you can see: a market security or one of your firm's custom securities. A row that does not answers `400` and names the row, for example "Row 2: No security has the ticker NOPE.", and nothing is written. The same happens for:

- a ticker and a CUSIP that name different securities;
- a CUSIP that more than one security has (send the ticker);
- a row with neither a ticker nor a CUSIP;
- the same security in two rows;
- weights that do not add up to 100%.

The [rules](#custom-securities) are the same as for updating a custom security; a market security answers `403`.

**Response:** `200` with the holdings, as [Get custom security holdings](#get-custom-security-holdings) returns them.

