# Rate Limits

To keep the API fast for everyone, every call to `/api/v1/` counts against two fair-use limits:

| Limit     | Rate                   | What it is for                                                   |
|-----------|------------------------|------------------------------------------------------------------|
| Burst     | 10 requests per second | Stops a runaway loop from flooding the API in a few seconds.     |
| Sustained | 5,000 requests per hour | Leaves room for a full sync of a large book, several times an hour. |

The limits are counted **per API user**: the StratiFi user the access token was issued to. All of that user's tokens,
and any MCP tool calls made on their behalf, share the same count. Different users are counted separately.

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

A request over either limit is not processed. It answers `429 Too Many Requests` with a `Retry-After` header: the
number of seconds to wait before sending the next request. Wait at least that long, then retry the same request.

## Staying within the limits

- **Page with larger pages.** List endpoints return 20 objects per page by default. Send `page_size` to read a large
  book in fewer requests, e.g. `/api/v1/accounts/?page_size=500`.
- **Read only what changed.** Re-read a full list only when you need to, rather than on every sync.
- **Space requests out.** Send requests one after another rather than in parallel bursts, and honor `Retry-After`
  when you get a `429`.

If your integration needs more than these limits allow, contact us at
<a class="link-primary" href="mailto:support@stratifi.com">support@stratifi.com</a>.
