# Integrations

An integration is a connection between a firm and a data provider: a custodian feed, a CRM or a portfolio system. Integrations and the history of their syncs are **read-only** through the API.

You see the same integrations as in the StratiFi app, and the disabled ones too: an advisor token needs access to the app's integrations page, and in a firm where each advisor connects their own integrations it sees only that advisor's. An API-user token sees the integrations of the firms it serves.

## Integration object definition

> Integration Object

```shell
{
    "id": 1204,
    "provider": "Orion",
    "adapter": "",
    "sync_status": "healthy",
    "last_sync": "2026-12-23T08:55:02.120000Z",
    "last_successful_sync": "2026-12-23T08:56:23.480000Z",
    "created": "2026-03-02T15:10:00Z",
    "modified": "2026-12-23T08:56:23.480000Z",
    "enabled": true,
    "consecutive_auth_failures": 0
}
```

| Name                      | Type     | Description                                                                       |
|---------------------------|----------|-----------------------------------------------------------------------------------|
| id                        | int      | Integration ID                                                                    |
| provider                  | string   | Name of the data provider, for example `Orion`                                    |
| adapter                   | string   | Name of the custodian of a direct data feed, for example `Fidelity`; empty for the other providers |
| sync_status               | string   | `healthy`, `warning`, `error` or `disabled`                                       |
| last_sync                 | datetime | When the last sync started; `null` when it never synced                           |
| last_successful_sync      | datetime | When the last successful sync finished; `null` when none did                      |
| created                   | datetime | When the integration was created                                                  |
| modified                  | datetime | When the integration was last changed                                             |
| enabled                   | bool     | Whether the integration syncs                                                     |
| consecutive_auth_failures | int      | Syncs in a row the provider refused to authenticate; `0` after one that works      |

## Integration run object definition

> Integration Run Object

```shell
{
    "id": 90211,
    "integration": 1204,
    "trigger": "scheduled",
    "triggered_by": null,
    "status": "succeeded",
    "started_at": "2026-12-23T08:55:01Z",
    "finished_at": "2026-12-23T08:56:23.500000Z",
    "elapsed_seconds": 82.5,
    "provider_wait_seconds": null,
    "counts": {
        "investors": {"created": 2, "updated": 14, "unchanged": 310},
        "accounts": {"created": 3, "updated": 41, "deleted": 1, "unchanged": 702},
        "transactions": {"written": 128}
    },
    "failed_stage": "",
    "error_kind": ""
}
```

| Name                  | Type     | Description                                                                                   |
|-----------------------|----------|-----------------------------------------------------------------------------------------------|
| id                    | int      | Run ID                                                                                        |
| integration           | int      | ID of the [integration](#integration-object-definition) that synced                           |
| trigger               | string   | What started the run, one of [these triggers](#integration-run-triggers)                      |
| triggered_by          | string   | Name of the person who started the run, or `StratiFi Support`; `null` when no person did, or when it is not known |
| status                | string   | One of [these statuses](#integration-run-statuses)                                            |
| started_at            | datetime | When the run started                                                                          |
| finished_at           | datetime | When it finished; `null` while it is running, and for a run that never reported its end       |
| elapsed_seconds       | float    | Seconds from start to finish; `null` when `finished_at` is                                    |
| provider_wait_seconds | float    | Seconds the provider took to prepare the data; `null` for the providers that answer at once   |
| counts                | object   | Records per kind of object and [action](#integration-run-actions). A kind the run did not touch is left out |
| failed_stage          | string   | Where a failed run stopped: `request`, `wait`, `pre_sync`, `fetch`, `prepare`, `process` or `post_sync`; empty when it is not known |
| error_kind            | string   | Why a run failed or was skipped, for example `auth`, `rate_limit`, `network`, `http_5xx`, `batch_not_ready`, `cooldown` or `abandoned`. New values can be added |

### Integration run triggers

| trigger   | Description                                                      |
|-----------|------------------------------------------------------------------|
| scheduled | The regular sync of the integration                              |
| manual    | Started by StratiFi Support                                      |
| connected | The first sync, started when the integration was connected       |
| client    | Started by a client who linked their accounts                    |
| backfill  | Loads transactions of past months                                |

### Integration run statuses

| status    | Description                                                                       |
|-----------|-----------------------------------------------------------------------------------|
| running   | Not finished yet, or waiting for the provider's data                              |
| succeeded | Finished without errors                                                           |
| failed    | Stopped by an error. `counts` has what it did before                              |
| skipped   | Nothing to do: the provider had no data, or it was asked for it too recently      |

### Integration run actions

| action            | Description                                                                          |
|-------------------|--------------------------------------------------------------------------------------|
| created           | A new object was created                                                             |
| updated           | The object was updated                                                               |
| positions_updated | Only the positions of the account changed                                            |
| deleted           | The object was archived                                                              |
| unchanged         | The provider sent the same data as the last time                                     |
| skipped           | Left out by the integration's settings                                               |
| duplicate         | The provider sent the same record twice                                              |
| not_created       | There is no such object in StratiFi and the integration may not create it            |
| invalid           | The record has no identifier                                                         |
| written           | Transactions only: created or updated. They are saved in bulk, without telling which |

## List integrations

> List Integrations

```shell
curl "https://backend.stratifi.com/api/v1/integrations/?enabled=true" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "count": 2,
    "next": null,
    "previous": null,
    "total_pages": 1,
    "results": [
        {...Integration Object},
        {...Integration Object}
    ]
}
```

-request-type: GET

-request-url: `/integrations/`

Results are paginated: `page` and `page_size` (default 20, at most 100).

**Filtering Fields**

| Name        | Type   | Description                                                                                                   |
|-------------|--------|---------------------------------------------------------------------------------------------------------------|
| company     | int    | ID of a [company](#companies): its own integrations, its advisors' and the ones attached to its advisors' investors |
| enabled     | bool   | `true` or `false`                                                                                             |
| sync_status | string | `healthy`, `warning`, `error` or `disabled`                                                                   |
| ordering    | string | `id`, `last_sync`, `last_successful_sync`, `created` or `modified`; prefix `-` for descending. Default `id`   |

## Get integration by id

> Get Integration by id

```shell
curl "https://backend.stratifi.com/api/v1/integrations/1204/" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/integrations/<integration_id>/`

Returns an [integration object](#integration-object-definition), or `404` when it does not exist or is not visible to you.

## List the runs of an integration

> List the runs of an Integration

```shell
curl "https://backend.stratifi.com/api/v1/integrations/1204/runs/?status=failed" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "count": 1,
    "next": null,
    "previous": null,
    "total_pages": 1,
    "results": [
        {...Integration Run Object}
    ]
}
```

-request-type: GET

-request-url: `/integrations/<integration_id>/runs/`

Returns the [runs](#integration-run-object-definition) newest first, paginated like the list of integrations. Runs are kept for 24 months.

**Filtering Fields**

| Name                          | Type     | Description                                      |
|-------------------------------|----------|--------------------------------------------------|
| status                        | string   | `running`, `succeeded`, `failed` or `skipped`    |
| trigger                       | string   | One of the [triggers](#integration-run-triggers) |
| started_after, started_before | datetime | Started at or after / at or before (ISO 8601)    |

An unknown `status` or `trigger` is rejected with a `400`.

## List the runs of every integration

> List the runs of every Integration

```shell
curl "https://backend.stratifi.com/api/v1/integrations/runs/?company=57&status=failed" \
  -H "Authorization: Bearer {{ access-token }}"
```

-request-type: GET

-request-url: `/integrations/runs/`

Returns the [runs](#integration-run-object-definition) of all the integrations you see, newest first and paginated. It takes the filters of [the runs of an integration](#list-the-runs-of-an-integration), plus:

| Name        | Type | Description                                                       |
|-------------|------|-------------------------------------------------------------------|
| company     | int  | ID of a [company](#companies), as in the list of integrations     |
| integration | int  | ID of an integration                                              |

A company or an integration you do not see returns no runs.
