# Risk and Tolerance

## Risk statuses

Calculating scores for a portfolio might take some time (from a few seconds to a few minutes). In order to make our
system more responsive, we calculate the scores in asynchronously. That means that when an account is created or
updated, we will be able to provide an immediate answer to the request and, at the same time, queue the score
calculation. In the response, we provide a readable status that indicates what is happening in background. The available
statuses are:

| Name              | Type   | Description                                                                                                                                   |
|-------------------|--------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| pending (Default) | string | The risk score calculation has not started                                                                                                    |
| ready             | string | The risk score is up to date with the portfolio's holdings                                                                                    |
| changed           | string | The holdings changed slightly since the score was calculated, for example after a price update. The score is refreshed in the weekly update   |
| outdated          | string | The holdings changed materially since the score was calculated. A new score is calculated within minutes; until then the previous one is returned |
| error             | string | The last risk score calculation failed                                                                                                        |
| processing        | string | Deprecated: no longer returned. Changes in the holdings are reported as `changed` or `outdated`                                               |

A holding change is material when a single holding's weight in the portfolio moves by 5 percentage points or more:
a holding added or removed, a large trade, or a holding replaced by another security.

## Scores Factors

> Scores Factors

```shell
{
    "overall": 8.1,
    "concentrated": 1.0,
    "correlation": 8.0,
    "tail": 9.0,
    "volatility": 8.0
}
```

| Name         | Type  | Description        |
|--------------|-------|--------------------|
| overall      | float | Overall score      |
| concentrated | float | Concentrated score |
| correlation  | float | Correlation score  |
| tail         | float | Tail score         |
| volatility   | float | Volatility score   |

## Scores Media

> Scores Images

```shell
{
    "overall": {
        "large": "https://scores-media.stratifi.com/10/large/81.png",
        "medium": "https://scores-media.stratifi.com/10/medium/81.png",
        "compact": "https://scores-media.stratifi.com/10/compact/81.png"
    },
    "concentrated": {
        "large": "https://scores-media.stratifi.com/10/large/10.png",
        "medium": "https://scores-media.stratifi.com/10/medium/10.png",
        "compact": "https://scores-media.stratifi.com/10/compact/10.png"
    },
    "correlation": {
        "large": "https://scores-media.stratifi.com/10/large/80.png",
        "medium": "https://scores-media.stratifi.com/10/medium/80.png",
        "compact": "https://scores-media.stratifi.com/10/compact/80.png"
    },
    "tail": {
        "large": "https://scores-media.stratifi.com/10/large/90.png",
        "medium": "https://scores-media.stratifi.com/10/medium/90.png",
        "compact": "https://scores-media.stratifi.com/10/compact/90.png"
    },
    "volatility": {
        "large": "https://scores-media.stratifi.com/10/large/80.png",
        "medium": "https://scores-media.stratifi.com/10/medium/80.png",
        "compact": "https://scores-media.stratifi.com/10/compact/80.png"
    }
}
```

| Name         | Type   | Description                   |
|--------------|--------|-------------------------------|
| overall      | string | Overall score image URLs      |
| concentrated | string | Concentrated score image URLs |
| correlation  | string | Correlation score image URLs  |
| tail         | string | Tail score image URLs         |
| volatility   | string | Volatility score image URLs   |

Notice that we provide 3 image versions for each one of the score factors. You can use the version that better adjust to
your site layout.

- large:

![large image](https://scores-media.stratifi.com/10/large/81.png)

- medium:

![medium image](https://scores-media.stratifi.com/10/medium/81.png)

- compact:

![compact image](https://scores-media.stratifi.com/10/compact/81.png)

## Risk Object Definition

> Risk Object

```shell
{
  "scores": {
      "overall": 8.1,
      "concentrated": 1.0,
      "tail": 9.0,
      "correlation": 8.0,
      "volatility": 8.0
  },
  "media": {
    "overall": {
        "large": "https://scores-media.stratifi.com/10/large/81.png",
        "medium": "https://scores-media.stratifi.com/10/medium/81.png",
        "compact": "https://scores-media.stratifi.com/10/compact/81.png"
    },
    "concentrated": {
        "large": "https://scores-media.stratifi.com/10/large/10.png",
        "medium": "https://scores-media.stratifi.com/10/medium/10.png",
        "compact": "https://scores-media.stratifi.com/10/compact/10.png"
    },
    "correlation": {
        "large": "https://scores-media.stratifi.com/10/large/80.png",
        "medium": "https://scores-media.stratifi.com/10/medium/80.png",
        "compact": "https://scores-media.stratifi.com/10/compact/80.png"
    },
    "tail": {
        "large": "https://scores-media.stratifi.com/10/large/90.png",
        "medium": "https://scores-media.stratifi.com/10/medium/90.png",
        "compact": "https://scores-media.stratifi.com/10/compact/90.png"
    },
    "volatility": {
        "large": "https://scores-media.stratifi.com/10/large/80.png",
        "medium": "https://scores-media.stratifi.com/10/medium/80.png",
        "compact": "https://scores-media.stratifi.com/10/compact/80.png"
    }
  },
  "status": "ready",
  "created": "2021-04-21T15:11:37.564188",
  "top_risk_attributions": [
      {
          "ticker_name": "VANGUARD TARGET 2045",
          "ticker": "OPPI",
          "risk": 0.9997862976486193,
          "weight": 99.763225
      },
      {
          "ticker_name": "Fha Non Int Bearing",
          "ticker": "UNTB",
          "risk": 0.00021370235138087705,
          "weight": 0.236775
      }
  ],
  "scenarios": [
      {
          "name": "Global Financial Crisis",
          "start_date": "2007-10-01",
          "end_date": "2009-03-31",
          "risk": 8.8,
          "portfolio_performance": -0.3127,
          "market_performance": -0.4612
      },
      {
          "name": "2013 Taper Tantrum",
          "start_date": "2013-01-01",
          "end_date": "2013-12-31",
          "risk": 8.1,
          "portfolio_performance": 0.1894,
          "market_performance": 0.3231
      },
      {
          "name": "Q4 2018",
          "start_date": "2018-10-01",
          "end_date": "2018-12-31",
          "risk": 7.9,
          "portfolio_performance": -0.0911,
          "market_performance": -0.1352
      },
      {
          "name": "2019",
          "start_date": "2019-01-01",
          "end_date": "2019-12-31",
          "risk": 7.7,
          "portfolio_performance": 0.2046,
          "market_performance": 0.3122
      },
      {
          "name": "Coronavirus Pandemic",
          "start_date": "2020-01-01",
          "end_date": "2020-03-31",
          "risk": 8.4,
          "portfolio_performance": -0.1433,
          "market_performance": -0.1943
      },
      {
          "name": "2022",
          "start_date": "2022-01-01",
          "end_date": "2022-12-31",
          "risk": null,
          "portfolio_performance": null,
          "market_performance": null
      }
  ]
}
```

| Name                                | Type                              | Description                         |
|-------------------------------------|-----------------------------------|-------------------------------------|
| scores                              | [Scores Factors](#scores-factors) | Risk score factors                  |
| media                               | [Scores Images](#scores-media)    | Risk score factors images           |
| status                              | [Risk Status](#risk-statuses)     | Risk score status                   |
| created                             | date                              | Score timestamp                     |
| top_risk_attributions[].ticker      | string                            | Risk attribution ticker             |
| top_risk_attributions[].ticker_name | string                            | Risk attribution ticker description |
| top_risk_attributions[].risk        | float                             | Risk attribution overall score      |
| top_risk_attributions[].weight      | float                             | Risk attribution weight             |
| scenarios                           | List                              | [Stress test periods](#stress-test-periods) |

## Stress Test Periods

`scenarios` lists how the portfolio would have done in past market periods, with the same periods and figures as the
Risk pages of the StratiFi app: the four standard periods, plus the extra ones (`Q4 2018`, `2022`) your firm has turned
on, ordered by start date.

| Name                              | Type           | Description                                                                                          |
|-----------------------------------|----------------|------------------------------------------------------------------------------------------------------|
| scenarios[].name                  | string         | Period name                                                                                          |
| scenarios[].start_date            | string         | Period start date                                                                                    |
| scenarios[].end_date              | string         | Period end date                                                                                      |
| scenarios[].risk                  | float or null  | Overall risk score in the period. Accounts and models only: investors and households do not have it  |
| scenarios[].portfolio_performance | float or null  | Return of the portfolio in the period, as a decimal fraction (`-0.1` is -10%)                        |
| scenarios[].market_performance    | float or null  | Return of the market in the period, as a decimal fraction                                            |

- A period without a result is listed with its dates and `null` values. `null` means no data; `0` is a real result.
- A portfolio without a result for any period has an empty list.
- For investors and households, a period uses the accounts that have a result for it.
- The firm is the one of the advisor the token belongs to. For an integration token, it is the firm that owns the
  account, model, investor or household.

## Tolerance Object Definition

> Tolerance Object

```shell
{
  "scores": {
      "overall": 6.4,
      "concentrated": 5.0,
      "correlation": 5.0,
      "tail": 5.0,
      "volatility": 8.0
  },
  "media": {
    "overall": {
        "large": "https://scores-media.stratifi.com/10/large/64.png",
        "medium": "https://scores-media.stratifi.com/10/medium/64.png",
        "compact": "https://scores-media.stratifi.com/10/compact/64.png"
    },
    "concentrated": {
        "large": "https://scores-media.stratifi.com/10/large/50.png",
        "medium": "https://scores-media.stratifi.com/10/medium/50.png",
        "compact": "https://scores-media.stratifi.com/10/compact/50.png"
    },
    "correlation": {
        "large": "https://scores-media.stratifi.com/10/large/50.png",
        "medium": "https://scores-media.stratifi.com/10/medium/50.png",
        "compact": "https://scores-media.stratifi.com/10/compact/50.png"
    },
    "tail": {
        "large": "https://scores-media.stratifi.com/10/large/50.png",
        "medium": "https://scores-media.stratifi.com/10/medium/50.png",
        "compact": "https://scores-media.stratifi.com/10/compact/50.png"
    },
    "volatility": {
        "large": "https://scores-media.stratifi.com/10/large/80.png",
        "medium": "https://scores-media.stratifi.com/10/medium/80.png",
        "compact": "https://scores-media.stratifi.com/10/compact/80.png"
    }
}
}
```

| Name   | Type                              | Description                    |
|--------|-----------------------------------|--------------------------------|
| scores | [Scores Factors](#scores-factors) | Tolerance score factors        |
| media  | [Scores Images](#scores-media)    | Tolerance score factors images |
