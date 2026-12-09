# Acting for an Advisor

Some resources only exist as an advisor's work: [proposal and IPS reports](#reports), [templates](#templates), [proposals](#proposals) and
[IPS documents](#investment-policy-statements). A call to them always acts as one advisor,
and runs with that advisor's permissions and visibility, exactly as in the StratiFi app.

- **An advisor's token** acts as that advisor. Any `advisor_id` it sends is ignored.
- **An API user's token** (an integration or a server-to-server client) must name the advisor it acts for with
  `advisor_id`: in the query string of a `GET` or `DELETE`, and in the JSON body or the query string of a `POST`,
  `PUT` or `PATCH`. The advisor must be an active advisor of a company the API user can reach (one it created, or one
  it holds an access grant on; a write needs a grant that allows writing).

> An API user lists an advisor's proposal reports

```shell
curl "https://backend.stratifi.com/api/v1/proposal-reports/?advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

> and renames one for them

```shell
curl -X PATCH "https://backend.stratifi.com/api/v1/proposal-reports/88412/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{"advisor_id": 2178, "name": "Q1 rebalance proposal"}'
```

The advisor acted for must be an analyst or above, and their firm must be active. Changes are recorded as made by the
token's user, with the advisor acted for kept alongside.

### Scopes

Reads (`GET`) need the `read` scope; every other method needs `write`.

### Errors

| Status | When                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------|
| 400    | An API user's call has no `advisor_id`, or it is not an integer                                         |
| 403    | The token lacks the scope; the advisor is below analyst, their firm is not active, or the feature is not enabled for the firm or the advisor |
| 404    | `advisor_id` names no active advisor of a company the API user can reach                                |
