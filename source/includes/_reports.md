# Reports

The proposal reports and IPS reports an advisor made in the StratiFi app: list them, read one, rename it, archive or
restore it, change its settings, or delete it. Creating a report, building its PDF, signing it and sending it for
review stay in the app.

- Every call [acts for an advisor](#acting-for-an-advisor): an API user sends `advisor_id`.
- You see the reports of the investors and prospects the advisor sees in the app.
- Only a `draft` or `archived` report can be changed or deleted. Once published (or sent for review) it is read-only
  and a change answers `409`.
- Scopes: `read` to list and get, `write` to update and delete.

## Report object definition

> Proposal Report Object

```shell
{
    "id": 88412,
    "name": "Q1 rebalance proposal",
    "status": "draft",
    "settings": {"sections": {…}, "allowSectionsOrder": true},
    "investor": 50211,
    "status_changed": "2026-11-18T15:02:11Z",
    "pdf_report": null,
    "signed_pdf_report": null,
    "uploaded_date": null,
    "created_by": {"id": 2178, "first_name": "Dana", "last_name": "Example"},
    "last_updated_by": {"id": 2178, "first_name": "Dana", "last_name": "Example"},
    "created": "2026-11-18T15:02:11Z",
    "modified": "2026-11-20T09:41:57Z",
    "proposal": 120455
}
```

| Name              | Type     | Description                                                                                         |
|-------------------|----------|-----------------------------------------------------------------------------------------------------|
| id                | int      | Report id                                                                                           |
| name              | string   | Name, at most 100 characters. Writable                                                              |
| status            | string   | One of [these statuses](#report-statuses). Writable between `draft` and `archived`                  |
| settings          | object   | The report's settings as the app stores them (sections, options and their order). Writable          |
| investor          | int      | Id of the investor or prospect reported on                                                          |
| status_changed    | datetime | When the status last changed                                                                        |
| pdf_report        | string   | URL of the report's PDF, when one was made                                                          |
| signed_pdf_report | string   | URL of the signed PDF, when there is one                                                            |
| uploaded_date     | datetime | When the PDF was uploaded                                                                           |
| created_by        | object   | `id`, `first_name` and `last_name` of the advisor who created it                                    |
| last_updated_by   | object   | `id`, `first_name` and `last_name` of the advisor who changed it last                               |
| created           | datetime | When the report was created                                                                         |
| modified          | datetime | When the report was last changed                                                                    |
| proposal          | int      | Proposal reports only: id of the proposal reported on                                               |
| ips               | int      | IPS reports only, instead of `proposal`: id of the IPS reported on                                  |

### Report statuses

| status             | Description                                                    |
|--------------------|----------------------------------------------------------------|
| draft              | Being prepared; can be changed and deleted                     |
| archived           | Hidden from the app's active list; can be changed and deleted  |
| published          | Read-only                                                      |
| review_requested   | Sent for review; read-only                                     |
| partially_reviewed | Reviewed by some of its reviewers; read-only                   |
| reviewed           | Reviewed by every reviewer; read-only                          |

### Errors

| Status | When                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------|
| 400    | A field is invalid, `status` is not `draft` or `archived`, or the body names a PDF or signature field (`pdf_report`, `signed_pdf_report`, `uploaded_date`, `last_uploaded_by`, `advisor_signature`, `advisor_signature_monitor`, `signature`, `signatory`); see also [acting for an advisor](#acting-for-an-advisor) |
| 403    | See [acting for an advisor](#acting-for-an-advisor)                                                     |
| 404    | The report does not exist or is not visible to the advisor                                              |
| 405    | `POST` or `PUT`: reports are created and replaced only in the app                                       |
| 409    | The report is published or under review, and read-only                                                  |

## List reports

> List proposal reports

```shell
curl "https://backend.stratifi.com/api/v1/proposal-reports/?investor=50211&status=draft,archived&advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "count": 2,
    "next": null,
    "previous": null,
    "total_pages": 1,
    "results": [
        {...Proposal Report Object},
        {...Proposal Report Object}
    ]
}
```

-request-type: GET

-request-url: `/proposal-reports/` or `/ips-reports/`

**Filtering Fields**

| Name                          | Type     | Description                                                                          |
|-------------------------------|----------|--------------------------------------------------------------------------------------|
| advisor_id                    | int      | API users: the advisor acted for                                                     |
| investor                      | int      | Only the reports of this investor or prospect                                        |
| status                        | string   | One or more [statuses](#report-statuses), comma separated                            |
| created_after, created_before | datetime | Created at or after / at or before (ISO 8601)                                        |
| ordering                      | string   | `id`, `created`, `modified`, `status_changed` or `name`; prefix `-` for descending. Default `-id` (newest first) |

## Get report by id

-request-type: GET

-request-url: `/proposal-reports/<id>/` or `/ips-reports/<id>/`

**Response:** the [report object](#report-object-definition).

## Update report

> Archive a proposal report

```shell
curl -X PATCH "https://backend.stratifi.com/api/v1/proposal-reports/88412/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{"advisor_id": 2178, "status": "archived"}'
```

```shell
{...Updated Proposal Report Object}
```

-request-type: PATCH

-request-url: `/proposal-reports/<id>/` or `/ips-reports/<id>/`

Send only the fields to change: `name`, `settings`, or `status` (`draft` or `archived`; archiving hides the report from
the app's active list and setting it back to `draft` restores it). Every other field is read-only.

**Response:** the updated [report object](#report-object-definition).

## Delete report

> Delete a draft IPS report

```shell
curl -X DELETE "https://backend.stratifi.com/api/v1/ips-reports/9031/?advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: DELETE

-request-url: `/proposal-reports/<id>/` or `/ips-reports/<id>/`

Deletes a `draft` or `archived` report, as the app's delete does, and answers `204`.
