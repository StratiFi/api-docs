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

Custom securities are the securities your firm creates in StratiFi, such as a private fund or a firm strategy. Through the API you can list them, create one, update its basic info and set its returns. Underlying holdings are not set here yet.

The rules are the StratiFi app's:

- a manager manages every custom security of the firm;
- any other advisor reaches them only when the firm allows advisors to manage custom securities, and can update only the ones they created;
- every write needs the `write` scope;
- an integration token acts as an advisor: send `advisor_id` (in the body of a write, in the query string of a list). Without it the request answers `400`. It must name an active advisor of a firm the token can read (to list) or write to (to create or update); otherwise the request answers `404`.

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
      "ticker": "CX_ABC_HRDI",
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
  "ticker": "CX_ABC_HRDI",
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
| ticker         | string | Required | Ticker. StratiFi adds your firm's custom prefix (`HRDI` is saved as, e.g., `CX_ABC_HRDI`); a ticker that already exists in StratiFi answers `400`. It cannot change later |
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
curl -X PATCH "https://backend.stratifi.com/api/v1/securities/ticker/CX_ABC_HRDI/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{"ticker_name": "Harbor Diversified II", "management_fee": 0.006}'
```

-request-type: PATCH

-request-url: `/securities/ticker/<ticker>/` or `/securities/cusip/<cusip>/`

Only the fields you send change. The fields are the ones of [create](#create-a-custom-security); sending a different `ticker` answers `400`, since a ticker cannot change. To clear a type, subtype or sector, send `null` or `"-"`, the value the `GET` shows for an unset one.

A CUSIP can be shared by more than one security you can see, for example a custom security created with a market security's CUSIP. Looking it up by that CUSIP answers `400`; use the ticker.

**Response:** `200` with the updated [security object](#securities).

### Set custom security returns

> Replace the whole series

```shell
curl -X POST "https://backend.stratifi.com/api/v1/securities/ticker/CX_ABC_HRDI/returns/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{
    "frequency": "monthly",
    "type": "returns",
    "format": "decimal",
    "returns": [
      {"date": "2024-01-31", "value": 0.012},
      {"date": "2024-02-29", "value": -0.004},
      {"date": "2024-03-31", "value": 0.021}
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

> Add or correct dates: corrects February and adds April

```shell
curl -X POST "https://backend.stratifi.com/api/v1/securities/ticker/CX_ABC_HRDI/returns/append/" \
  -H "Authorization: Bearer {{ access-token }}" \
  -H "Content-Type: application/json" \
  -d '{
    "frequency": "monthly",
    "type": "returns",
    "format": "decimal",
    "returns": [
      {"date": "2024-02-29", "value": -0.002},
      {"date": "2024-04-30", "value": 0.007}
    ]
  }'
```

-request-type: POST

-request-url: `/securities/{ticker|cusip}/<value>/returns/` (replace) or `/securities/{ticker|cusip}/<value>/returns/append/` (append)

The URL decides what happens to the returns already published. The body is the same for both:

| URL | Mode | What it does |
|-----|------|--------------|
| `.../returns/` | Replace | The series you send becomes the security's whole series. **Published dates you leave out are deleted.** To keep the history, send it all. |
| `.../returns/append/` | Append | The dates you send are added, and a date already there is overwritten. No date is deleted. Use it to send each new month. |

StratiFi stores daily returns. A monthly series is converted to daily with the security's benchmark, so each day follows the benchmark and each month compounds to the return you sent. On append, the months you send are converted together with the months already published, and only the months you send are written.

| Parameter     | Type   |          | Description |
|---------------|--------|----------|-------------|
| frequency     | string | Required | `daily` or `monthly` |
| type          | string | Required | `returns` (period returns) or `prices` |
| format        | string | Required for returns | `decimal` (`0.012`) or `percentage` (`1.2`) |
| returns       | list   | Required | One `{"date": "YYYY-MM-DD", "value": number}` per date; each date once, and one row a month in a monthly series |
| advisor_id    | int    | Integration tokens only | The advisor to act as |

The upload goes through the same flow as the StratiFi upload page, with its checks and rules (see [Custom Securities](#custom-securities)). At a firm that reviews returns, only users granted Bulk Update Returns can upload, and the upload waits for a manager to approve it; the review screen warns that a replace deletes the published dates it does not hold. At a firm that does not review returns, a replace is published at once and cannot be undone: check the series before you send it.

**Response:** `202` with the upload. It is processed in the background; follow it with [Get a returns upload](#get-a-returns-upload). A bad row answers `400` and names the row, for example `returns[1].date`, or "Row 3 repeats the date 2024-01-31 of row 1". A monthly series with two rows in one month answers `400`, and so does a `daily` series of three rows or more with each row in a month of its own, since that is a monthly series: send `frequency` `monthly`. While an earlier upload of the same security is `pending`, `processing`, `draft` (waiting for review) or `approved` and not yet published, a new one answers `400`: at a firm that reviews returns, a manager has to approve or reject the earlier upload first.

### Get a returns upload

> Get a returns upload

```shell
curl "https://backend.stratifi.com/api/v1/securities/ticker/CX_ABC_HRDI/returns/uploads/9012/" \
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

