# Rate Limits

To keep the API fast for everyone, every call to `/api/v1/` counts against two fair-use limits, and return series add a third:

| Limit     | Rate                   | What it is for                                                   |
|-----------|------------------------|------------------------------------------------------------------|
| Burst     | 10 requests per second | Stops a runaway loop from flooding the API in a few seconds.     |
| Sustained | 5,000 requests per hour | Leaves room for a full sync of a large book, several times an hour. |
| Returns   | 1,000 requests per hour | Counts only the `.../returns/` calls, on top of the two above.      |

The limits are counted **per API user**: the StratiFi user the access token was issued to. All of that user's tokens
share the same count, and so do the calls an AI assistant makes for them through StratiFi's MCP server (each MCP
message is one request). Different users are counted separately.

List pages also hold at most 100 objects; see [Pagination](#pagination).

## When you go over a limit

> A throttled request

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 42
Content-Type: application/json

{
  "error": {
    "reason": "Throttled",
    "code": 429,
    "message": "Request was throttled. Expected available in 42 seconds."
  }
}
```

A request over any limit is not processed. It answers `429 Too Many Requests` with a `Retry-After` header: the
number of seconds to wait before sending the next request. Wait at least that long, then retry the same request.

## Staying within the limits

> Look up the accounts you track by your own identifier

```shell
# Once: store your system's id on the object when you create it (or later, with PATCH)
curl -X POST "https://backend.stratifi.com/api/v1/accounts/" \
  -H "Authorization: Bearer $TOKEN" -H "Content-Type: application/json" \
  -d '{"name": "Smith IRA", "investor": 31, "external_id": "acct-48213"}'

# Every sync after that: one request per object, instead of paging the whole book
curl "https://backend.stratifi.com/api/v1/accounts/?external_id=acct-48213" \
  -H "Authorization: Bearer $TOKEN"
```

- **Save your own identifier in `external_id`, then filter by it.** Accounts, investors, households, models, advisors,
  teams and companies all take an `external_id`. Set it to the id the object has in your system when you create it,
  and look the object up with `?external_id=` (e.g. `/api/v1/accounts/?external_id=acct-48213`) rather than reading
  the entire book to find it. Combine it with the endpoint's other **Filtering Fields** to narrow a list further, e.g.
  `/api/v1/accounts/?investor=31` for one client's accounts.
- **Read only what changed.** Re-read a full list only when you need to, rather than on every sync.
- **Use full pages when you do page.** List endpoints return 20 objects per page by default and up to 100 with
  `page_size=100`; see [Pagination](#pagination).
- **Space requests out.** Send requests one after another rather than in parallel bursts, and honor `Retry-After`
  when you get a `429`.

If your integration needs more than these limits allow, contact us at
<a class="link-primary" href="mailto:support@stratifi.com">support@stratifi.com</a>.
