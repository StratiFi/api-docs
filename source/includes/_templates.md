# Templates

The firm's proposal and IPS templates: the sections a proposal or an IPS report shows, their text and their order. List, read, create, change, delete, approve, archive and unarchive them.

- Every call [acts for an advisor](#acting-for-an-advisor): an API user sends `advisor_id`, except for
  `GET /templates/schema/`, which needs none.
- The app's rules apply unchanged. A manager sees and changes every template of the firm. An advisor sees their own
  templates and the published ones. An advisor who is not a manager creates, changes, deletes, archives and
  unarchives templates only when the firm lets advisors create templates, and then only the ones they created; their
  new templates start as drafts. Of those actions, only editing (`PUT` or `PATCH`) is limited to drafts. Only a
  manager approves.
- A template a proposal uses can't be deleted (`409`).
- Scopes: `read` to list, get and read the schema, `write` for everything else.

## Template object definition

> Template Object

```shell
{
    "id": 4127,
    "name": "Growth proposal",
    "type": "proposal",
    "status": "published",
    "approved": "2026-10-02T14:11:08Z",
    "approved_by": "Morgan Sample",
    "created_by": {"id": 2178, "first_name": "Dana", "last_name": "Example"},
    "last_updated_by": "Morgan Sample",
    "created": "2026-09-30T18:20:44Z",
    "modified": "2026-10-02T14:11:08Z",
    "content": {
        "_cover": {"cover": true, "order": 0, "title": "Investment Proposal", …},
        "prism": {
            "order": 2,
            "title": "PRISM Analysis",
            "body": "<p>PRISM, StratiFi's portfolio risk tool, …</p>",
            "hidden": false,
            "allowHide": true,
            "allowEdit": true,
            "allowChangeText": true
        },
        "performance": {…},
        "myDisclaimer": {"custom": true, "order": 24, "title": "Disclaimer", "body": "<p>…</p>"},
        …
    },
    "settings": {"allowSectionsOrder": true}
}
```

| Name            | Type     | Description                                                                                                    |
|-----------------|----------|----------------------------------------------------------------------------------------------------------------|
| id              | int      | Template id                                                                                                    |
| name            | string   | Name, at most 100 characters. A name already used by another template of the same type gets a ` #2` suffix; left empty it is `Untitled template` |
| type            | string   | `proposal` or `ips`. Required on create; it can't change afterwards                                            |
| status          | string   | `published`, `draft` or `archived`. A template a manager creates is published; one an advisor creates is a draft until a manager approves it |
| approved        | datetime | When it was approved                                                                                           |
| approved_by     | string   | Name of the user who approved it                                                                               |
| created_by      | object   | `id`, `first_name` and `last_name` of the advisor who created it                                               |
| last_updated_by | string   | Name of the user who changed it last                                                                           |
| created         | datetime | When it was created                                                                                            |
| modified        | datetime | When it was last changed                                                                                       |
| content         | object   | The [sections](#template-content), keyed by name. Not in lists                                                 |
| settings        | object   | The template's settings, such as `allowSectionsOrder`. Not in lists                                            |

### Template content

`content` is always the **effective content**: the template's own sections, or the type's default sections when it
has none of its own. Write it whole: what you send replaces the stored sections, so send back every section you read,
changed or not. Send `null` (or `{}`) to go back to the default sections.

Each section is an object. The fields StratiFi reads are typed, and any other field is kept as sent:

| Field           | Type   | Description                                                                                  |
|-----------------|--------|----------------------------------------------------------------------------------------------|
| order           | number | Position of the section in the report                                                        |
| title           | string | Plain text; markup is stripped on save                                                       |
| body            | string | HTML, stored as sent and sanitized where it is rendered                                      |
| hidden          | bool   | Whether the section is left out of the report                                                |
| allowHide, allowEdit, allowChangeText | bool | What an advisor may change on the section when building a report       |
| customActions   | object | Toggles keyed by name, each with `label`, `allowed`, `value`, `order`, `permission`, `default` |
| disclosure      | object | Disclosures by kind (`period_adjusted`, `missing_data`), each with `text` (HTML) and `hidden` |

A key that is not one of the default sections is a **custom section**, which also takes `custom`, `attachment`, `url`,
`attachmentId` and `attachmentName` (an embedded PDF). `GET /templates/schema/` returns the full JSON Schema; a write
whose content does not match it answers `400` with the problems listed by section and field.

### Errors

| Status | When                                                                                                    |
|--------|---------------------------------------------------------------------------------------------------------|
| 400    | A field is invalid, `content` does not match the schema, or `type` changes on update; see also [acting for an advisor](#acting-for-an-advisor) |
| 403    | The advisor is not a manager and: the firm does not let advisors create templates; the template is not one they created; they edit a template that is no longer a draft; or they approve; see also [acting for an advisor](#acting-for-an-advisor) |
| 404    | The template does not exist or is not visible to the advisor                                            |
| 409    | Delete only: a proposal uses the template                                                               |

## List templates

> List the firm's published IPS templates

```shell
curl "https://backend.stratifi.com/api/v1/templates/?type=ips&status=published&advisor_id=2178" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "count": 3,
    "next": null,
    "previous": null,
    "total_pages": 1,
    "results": [
        {...Template Object without content and settings},
        …
    ]
}
```

-request-type: GET

-request-url: `/templates/`

**Filtering Fields**

| Name       | Type   | Description                                                                                       |
|------------|--------|---------------------------------------------------------------------------------------------------|
| advisor_id | int    | API users: the advisor acted for                                                                  |
| type       | string | `proposal` or `ips`                                                                               |
| status     | string | `published`, `draft` or `archived`                                                                |
| search     | string | Part of the name                                                                                  |
| ordering   | string | `id`, `name`, `status`, `created` or `modified`; prefix `-` for descending. Default: by status, then newest first |

## Get template by id

-request-type: GET

-request-url: `/templates/<id>/`

**Response:** the [template object](#template-object-definition), with its effective `content` and `settings`.

## Get the content schema

> The JSON Schema of template content

```shell
curl "https://backend.stratifi.com/api/v1/templates/schema/" \
  -H "Authorization: Bearer {{ access-token }}"
```

```shell
{
    "title": "TemplateContent",
    "description": "The sections of a proposal or IPS template, keyed by name. …",
    "type": "object",
    "properties": {
        "_cover": {"anyOf": [{"$ref": "#/$defs/Section"}, {"type": "null"}]},
        "prism": {"anyOf": [{"$ref": "#/$defs/Section"}, {"type": "null"}]},
        …
    },
    "additionalProperties": {"$ref": "#/$defs/CustomSection"},
    "$defs": {"Section": {…}, "CustomSection": {…}, "CustomAction": {…}, "DisclosureEntry": {…}}
}
```

-request-type: GET

-request-url: `/templates/schema/`

The JSON Schema of `content`, for both template types. It needs no `advisor_id`.

## Create template

> Create a proposal template

```shell
curl -X POST "https://backend.stratifi.com/api/v1/templates/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{
    "advisor_id": 2178,
    "name": "Income proposal",
    "type": "proposal"
  }'
```

```shell
{...New Template Object}
```

-request-type: POST

-request-url: `/templates/`

**Request Parameters**

| Parameter | Type   |          |
|-----------|--------|----------|
| type      | string | Required |
| name      | string | Optional |
| content   | object | Optional; without it the template uses the type's default sections |
| settings  | object | Optional |

**Response:** `201` with the new [template object](#template-object-definition).

## Update template

> Rename a template and hide a section

```shell
curl -X PATCH "https://backend.stratifi.com/api/v1/templates/4127/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{"advisor_id": 2178, "name": "Growth proposal 2027", "content": {…every section, with "burndown": {…, "hidden": true}}}'
```

-request-type: PUT/PATCH

-request-url: `/templates/<id>/`

Takes the same fields as create; `type` can't change. A manager changes any template of the firm; an advisor only
their own drafts, and only when the firm lets advisors create templates.

**Response:** the updated [template object](#template-object-definition).

## Delete template

-request-type: DELETE

-request-url: `/templates/<id>/`

A manager deletes any template of the firm; an advisor deletes their own templates in any status, when the firm lets
advisors create templates. Answers `204`, or `409` when a proposal uses the template.

## Approve, archive and unarchive

> Approve a draft template (managers only)

```shell
curl -X POST "https://backend.stratifi.com/api/v1/templates/4131/approve/" \
  -H "Authorization: Bearer {{ access-token }}" -H "Content-Type: application/json" \
  -d '{"advisor_id": 2101}'
```

-request-type: POST

-request-url: `/templates/<id>/approve/`, `/templates/<id>/archive/` or `/templates/<id>/unarchive/`

| Action    | Effect                                                         | Who                                              |
|-----------|----------------------------------------------------------------|--------------------------------------------------|
| approve   | Publishes the template and records who approved it and when    | Managers                                         |
| archive   | Moves the template to `archived`                               | Managers; advisors for their own templates when the firm lets advisors create templates |
| unarchive | For a manager, moves the template back to `published`. For anyone else, moves it back to `draft` and clears its approval, so a manager must approve it again | Managers; advisors for their own templates when the firm lets advisors create templates |

**Response:** the [template object](#template-object-definition) in its new status.
