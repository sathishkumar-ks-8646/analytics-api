---
type: API Endpoint
title: Batch Import Data into Existing Table
description: Loads an existing table from several uploads belonging to one import job.
resource: "https://analyticsapi.zoho.com/restapi/v2/bulk/workspaces/{workspace-id}/views/{view-id}/data/batch"
tags:
  - zoho-analytics
  - rest-api-v2
  - data-operations
  - async-data-import
  - post
  - data
api:
  operation_id: batchImportExistingTable
  method: POST
  path: "/restapi/v2/bulk/workspaces/{workspace-id}/views/{view-id}/data/batch"
  domain: data-operations
  group: async-data-import
  api_units:
    api_id: 8005
    action: BATCH_IMPORT_FILE_UPLOAD
    category: BULK
    units: 0
    units_basis: per_request
    units_variable: true
    units_note: "Variable - the batch upload requests themselves cost 0; units are charged once, on the rows imported by the final batch, based on `importType`: 10 units per 1000 rows (`append`, `truncateadd`), 15 units per 1000 rows (`updateadd`)"
    category_frequency_limit: 40 requests/minute
  oauth_scopes:
    - ZohoAnalytics.data.create
  org_id_header: required
  config_parameter:
    location: multipart
    required: true
  request_content_type: multipart/form-data
  success_status: 200
  response_content_types:
    - application/json
  permission_required: "The authenticated user must be an Account Admin or Organization Admin, or a Workspace Admin, or any user holding the import permission matching the requested importType — see Permission Model."
  error_codes:
    - 7092
    - 7104
    - 7107
    - 7164
    - 7165
    - 7203
    - 7248
    - 7301
    - 7319
    - 7336
    - 7337
    - 7338
    - 7340
    - 7512
    - 8079
    - 8119
    - 8125
    - 8126
    - 8127
    - 8134
    - 8148
    - 8149
    - 8504
    - 8535
  openapi:
    file: "/references/openapi/data-operations-grouped-api.json"
    pointer: "#/paths/~1restapi~1v2~1bulk~1workspaces~1{workspace-id}~1views~1{view-id}~1data~1batch/post"
    config_schema: BatchImportConfigExistingTable
    response_schema: BatchImportSuccessResponse
  sdk_examples: "/sdk-examples/data-operations/async-data-import/batch-import-existing-table.md"
sources:
  - id: openapi-spec
    resource: "/references/openapi/data-operations-grouped-api.json"
    title: OpenAPI 3 specification - data-operations-grouped-api.json
    author: team:zoho-analytics-api-docs
    last_modified: 2026-10-26T10:54:58Z
generated:
  by: process:build_okf
  at: 2026-10-27T19:31:48Z
status: stable
---

# Summary

**POST `/restapi/v2/bulk/workspaces/{workspace-id}/views/{view-id}/data/batch`** - Batch Import Data into Existing Table (Asynchronous & Batch Data Import / Data Operations).

Loads an existing table from several uploads belonging to one import job. Called once per batch.

From the OpenAPI specification:

Loads an existing table from several uploads belonging to one import job. Called once per batch.

 The Batch Import API allows you to upload large amounts of data in batches. A large data file is split into small batches, each batch not exceeding 100 MB, and imported using batch import. Alternatively, you can also use Zoho Analytics SDKs to simplify the batching process.

To import large amounts of data using Batch Import, follow the steps below:

- Split the large CSV file into batches (each batch not exceeding 100MB) and upload the first batch using the Batch Import API's {"batchKey":"start"} attribute.
- The server will generate a unique job ID and batch key for the import job and send them to the user in the response.
- Use the received batch key to submit the subsequent batches to the Batch Import API.
- Mark the end of the upload by adding {"isLastBatch":true} to the final batch.

You can check the import job status using the 'Get Import Job Details' API with the jobId received in the response.

Notes:
- After the first batch is imported, scheduled import of the remaining batches begins automatically.
- For 'Append' and 'UpdateAdd' import types, each batch is committed individually.
- For 'TruncateAdd', data is committed only after the final batch is uploaded.
- Batch order is preserved throughout.
- An import summary is stored upon job completion or failure.

# Endpoint

| Attribute | Value |
|---|---|
| Operation ID | `batchImportExistingTable` |
| HTTP method | POST |
| URL | `/restapi/v2/bulk/workspaces/{workspace-id}/views/{view-id}/data/batch` |
| Base URL | `https://analyticsapi.zoho.com` (data-center specific, see [Data centers](../../../foundations/data-centers.md)) |
| OAuth scope | [`ZohoAnalytics.data.create`](../../../foundations/oauth-scopes.md#zohoanalyticsdatacreate) |
| ZANALYTICS-ORGID header | **Required** - Organisation ID of the workspace. |
| Permission required | The authenticated user must be an Account Admin or Organization Admin, or a Workspace Admin, or any user holding the import permission matching the requested importType — see Permission Model. See [Roles & permissions](../../../foundations/roles-and-permissions.md). |
| CONFIG parameter | JSON object sent as the `CONFIG` part of a `multipart/form-data` body - **mandatory** |
| Request Content-Type | `multipart/form-data` |
| Success response | HTTP 200 - `application/json` |
| API units | Variable - the batch upload requests themselves cost 0; units are charged once, on the rows imported by the final batch, based on `importType`: 10 units per 1000 rows (`append`, `truncateadd`), 15 units per 1000 rows (`updateadd`) - action `BATCH_IMPORT_FILE_UPLOAD` (api-id `8005`), **BULK** category. See [API units](../../../foundations/api-units.md). |
| Frequency limit | 40 requests/minute across all **BULK**-category calls of the organization. See [API units](../../../foundations/api-units.md#unit-categories-and-frequency-limits). |
| OpenAPI | [`data-operations-grouped-api.json`](../../../references/openapi/data-operations-grouped-api.json) - pointer `#/paths/~1restapi~1v2~1bulk~1workspaces~1{workspace-id}~1views~1{view-id}~1data~1batch/post`; CONFIG schema `BatchImportConfigExistingTable`; response schema `BatchImportSuccessResponse` |

# Request

## Headers

| Header | Value | Required | Notes |
|---|---|---|---|
| `Authorization` | `Zoho-oauthtoken <access-token>` | Required | OAuth 2.0 access token carrying `ZohoAnalytics.data.create`. See [Authentication](../../../foundations/authentication.md). |
| `ZANALYTICS-ORGID` | `<org-id>` | Required | Organization ID, shown in the Zoho Analytics UI under Settings > Organisation. See [Identifiers](../../../foundations/identifiers.md). |
| `Content-Type` | `multipart/form-data; boundary=...` | Required | CONFIG and the payload (FILE or DATA) are sent as form parts. |

## Path Parameters

| Parameter | Type | Description | Source |
|---|---|---|---|
| `{workspace-id}` | string | ID of the workspace. | [How to obtain](../../../foundations/identifiers.md#workspace-id) |
| `{view-id}` | string | ID of the view. | [How to obtain](../../../foundations/identifiers.md#view-id) |

## CONFIG Parameters

CONFIG is **mandatory on every batch**.

| Parameter | Type | Mandatory | Default | Description |
|-----------|------|-----------|---------|-------------|
| `batchKey` | String | **Yes** | — | `"start"` on the first batch; the returned key on every following batch. |
| `isLastBatch` | Boolean | No | `false` | Set `true` on the final batch to close the job and commit. |
| `importType` | String (enum) | **Yes on the first batch** | — | `APPEND`, `TRUNCATEADD`, or `UPDATEADD`. See [`importType` Values](create-import-job-existing-table.md#importtype-values). Ignored on follow-up batches. |
| `autoIdentify` | Boolean | **Yes on the first batch** | — | When `false`, `delimiter`, `quoted`, and `commentChar` become mandatory. Ignored on follow-up batches. |
| `matchingColumns` | JSONArray of String | Conditional* | — | Read from the first batch only. Every name must exist in the table (`7107`). |
| *(shared options)* | — | No | — | Read from the **first batch only**. See [Shared CONFIG Attributes](overview.md#shared-config-attributes). |

\* `matchingColumns` is **mandatory** when `importType` is `UPDATEADD`, and ignored otherwise.

> There is **no `fileType` attribute** — batch import accepts CSV only.

## Other Body Parts

| Part | Type | Description |
|---|---|---|
| `FILE` | string (binary) | The batch file to be imported. Format should be multipart/form-data. Maximum allowed size per batch is 100 MB. |

## Notes from the OpenAPI specification

The CSV specific attributes - commentChar, delimiter and quoted - are mandatory if autoIdentify is set to false.

# Response

## Success Response

HTTP `200` with content type `application/json`. JSON responses use the standard envelope `{ "status": "success", "summary": ..., "data": {...} }` described in [Response envelope](../../../foundations/response-envelope.md).

## Response Fields

| Field | Type | Description |
|-------|------|--------------|
| `status` | String | `"success"` on a successful call, `"failure"` on error. |
| `summary` | String | Localised operation summary. `"Create bulk import job"`. |
| `data` | JSONObject | Response payload wrapper. |
| `data.batchKey` | String | The job's batch key. Generated on the first batch, echoed by every subsequent batch. |
| `data.jobId` | String | ID of the import job, constant across all batches. |

> Identical in shape to [Batch Import Data into New Table](batch-import-new-table.md).

# Examples

## Sample Requests

**Case 1 — First batch of an `UPDATEADD` merge**

```http
POST /restapi/v2/bulk/workspaces/466206000000071000/views/466206000003154002/data/batch HTTP/1.1
Host: analyticsapi.zoho.com
Authorization: Zoho-oauthtoken 1000.xxxxxx.yyyyyy
ZANALYTICS-ORGID: 700000123456
Content-Type: multipart/form-data; boundary=----ZohoBoundary

------ZohoBoundary
Content-Disposition: form-data; name="CONFIG"

{
    "batchKey": "start",
    "isLastBatch": false,
    "importType": "UPDATEADD",
    "autoIdentify": true,
    "matchingColumns": ["Region", "Product"],
    "onError": "SETCOLUMNEMPTY"
}
------ZohoBoundary
Content-Disposition: form-data; name="FILE"; filename="Sales_batch1.csv"
Content-Type: text/csv

<batch 1 contents>
------ZohoBoundary--
```

**Case 2 — Follow-up batch**

```http
POST /restapi/v2/bulk/workspaces/466206000000071000/views/466206000003154002/data/batch HTTP/1.1
Host: analyticsapi.zoho.com
Authorization: Zoho-oauthtoken 1000.xxxxxx.yyyyyy
ZANALYTICS-ORGID: 700000123456
Content-Type: multipart/form-data; boundary=----ZohoBoundary

------ZohoBoundary
Content-Disposition: form-data; name="CONFIG"

{
    "batchKey": "1694703482470_1767024000008426012_SalesTable",
    "isLastBatch": false
}
------ZohoBoundary
Content-Disposition: form-data; name="FILE"; filename="Sales_batch2.csv"
Content-Type: text/csv

<batch 2 contents>
------ZohoBoundary--
```

**Case 3 — Final batch of a `TRUNCATEADD` replacement (commits everything at this point)**

```http
POST /restapi/v2/bulk/workspaces/466206000000071000/views/466206000003154002/data/batch HTTP/1.1
Host: analyticsapi.zoho.com
Authorization: Zoho-oauthtoken 1000.xxxxxx.yyyyyy
ZANALYTICS-ORGID: 700000123456
Content-Type: multipart/form-data; boundary=----ZohoBoundary

------ZohoBoundary
Content-Disposition: form-data; name="CONFIG"

{
    "batchKey": "1694703482470_1767024000008426012_SalesTable",
    "isLastBatch": true
}
------ZohoBoundary
Content-Disposition: form-data; name="FILE"; filename="Sales_batch3.csv"
Content-Type: text/csv

<batch 3 contents>
------ZohoBoundary--
```

**Case 4 — White Label / Client Portal workspace (first batch)**

```http
POST /restapi/v2/bulk/workspaces/466206000000071009/views/466206000003154099/data/batch HTTP/1.1
Host: portal.customdomain.com
Authorization: Zoho-oauthtoken 1000.xxxxxx.yyyyyy
ZANALYTICS-ORGID: 700000654321
Content-Type: multipart/form-data; boundary=----ZohoBoundary

------ZohoBoundary
Content-Disposition: form-data; name="CONFIG"

{
    "batchKey": "start",
    "isLastBatch": false,
    "importType": "APPEND",
    "autoIdentify": true
}
------ZohoBoundary
Content-Disposition: form-data; name="FILE"; filename="PortalSales_batch1.csv"
Content-Type: text/csv

<batch 1 contents>
------ZohoBoundary--
```

## Sample Responses

**HTTP 200 OK — Batch accepted**

```json
{
    "status": "success",
    "summary": "Create bulk import job",
    "data": {
        "batchKey": "1694703482470_1767024000008426012_SalesTable",
        "jobId": "1767024000008787015"
    }
}
```

**HTTP 400 Bad Request — The `batchKey` belongs to a different table**

```json
{
    "status": "failure",
    "summary": "BATCH_IMPORT_VIEWID_MISMATCH",
    "data": {
        "errorCode": 7340,
        "errorMessage": "The given view does not match the view associated with this batch key."
    }
}
```

**HTTP 400 Bad Request — The `batchKey` is not recognised**

```json
{
    "status": "failure",
    "summary": "BATCH_IMPORT_INVALID_KEY",
    "data": {
        "errorCode": 7338,
        "errorMessage": "The batch key 1694703482470_1767024000008426012_SalesTable is not valid."
    }
}
```

## SDK Examples

Code samples in cURL, C#, Go, Java, PHP, Python, Node.js, Ruby, Deluge (Zoho scripting) are in [SDK examples for Batch Import Data into Existing Table](../../../sdk-examples/data-operations/async-data-import/batch-import-existing-table.md). Client construction is described in [SDK clients](../../../foundations/sdk-clients.md).

# Notes & Behaviour

| Aspect | Detail |
|--------|--------|
| **The `batchKey` is bound to one table** | A key opened against one view cannot be used to upload batches into another; the mismatch is rejected with `7340`. This is the one validation that [Batch Import Data into New Table](batch-import-new-table.md) does not have. |
| **Commit timing depends on `importType`** | `APPEND` and `UPDATEADD` commit each batch as it arrives, so rows appear progressively. `TRUNCATEADD` commits only after the final batch — the existing rows are replaced in a single step at the end. |
| **`TRUNCATEADD` across batches is the safer replacement pattern** | Because nothing is deleted until the last batch lands, an abandoned `TRUNCATEADD` batch job leaves the original data intact — unlike the single-call [Create Import Job for an Existing Table (Asynchronous)](create-import-job-existing-table.md), which deletes first. |
| **Configuration is read once** | `importType`, `matchingColumns`, `autoIdentify`, and all parsing options come from the first batch. |
| **The required permission depends on `importType`** | Checked when the job is opened, on the first batch. |
| **CSV only** | No `fileType` attribute. |
| **The job must be closed** | Without `isLastBatch: true` the job never commits and holds a concurrent-job slot. |
| **Dependency chain** | [Get View List](../../views-management/view-operations/get-views.md) → `<view-id>` → [Get Table Metadata](../../data-modeling-and-schema/table-and-schema/get-table-metadata.md) → first batch → `data.batchKey` + `data.jobId` → follow-up batches → final batch → [Get Import Job Details](get-import-job-details.md). |

# Error Codes

Every failure returns HTTP 4xx/5xx with the JSON error envelope; `data.errorCode` carries the code below. Full definitions are in the [Error code catalog](../../../foundations/error-codes.md).

| Code | HTTP | Reason | Solution |
|---|---|---|---|
| [7005](../../../foundations/error-codes.md#error-7005) | 500 | Unexpected error on the Zoho Analytics server while processing an otherwise valid request. Not caused by the request payload. | Retry after a short interval. If the error persists, contact Zoho Analytics support quoting the error code and the time of the request. |
| [7092](../../../foundations/error-codes.md#error-7092) | 400 | `DDL_LOCK_SINCE_IMPORT_IN_PROGRESS` — Another import holds a DDL lock on this table. | Retry once it has finished. |
| [7104](../../../foundations/error-codes.md#error-7104) | 404 | `META_OBJECT_NOT_PRESENT` — The view does not exist. | Verify `<view-id>`. |
| [7107](../../../foundations/error-codes.md#error-7107) | 400 | `META_OBJECT_NOT_PRESENT` — A column named in `matchingColumns` is not present. | Verify the names via [Get Table Metadata](../../data-modeling-and-schema/table-and-schema/get-table-metadata.md). |
| [7164](../../../foundations/error-codes.md#error-7164) | 400 | `SYSTEM_TABLE_DATA_MOD` — System table data cannot be modified. | Target a user-created table. |
| [7165](../../../foundations/error-codes.md#error-7165) | 400 | `SNAPSHOT_TABLE_DATAMOD` — Snapshot table data cannot be modified. | Target a non-snapshot table. |
| [7203](../../../foundations/error-codes.md#error-7203) | 400 | `IMPORT_FILE_EMPTY` — No file was uploaded for this batch, or it is empty. | Attach a non-empty `FILE` part. |
| [7248](../../../foundations/error-codes.md#error-7248) | 400 | `INVALID_FILE_CONTENT` — The batch could not be parsed as CSV. | Batch import accepts CSV only. |
| [7301](../../../foundations/error-codes.md#error-7301) | 403 | `SECURITY_NOT_PERMITTED` — The user lacks the import permission matching `importType`. | Grant the specific import permission, or use a permitted `importType`. |
| [7319](../../../foundations/error-codes.md#error-7319) | 400 | `OBJID_NOT_BELONGS_TO_DB` — The table does not belong to the specified workspace. | Ensure `<workspace-id>` and `<view-id>` are consistent. |
| [7336](../../../foundations/error-codes.md#error-7336) | 400 | `BATCH_IMPORT_LIMIT_EXCEEDED` — More than 100 batches were sent for one job. | Use larger batches. |
| [7337](../../../foundations/error-codes.md#error-7337) | 400 | `BATCH_IMPORT_LAST_BATCH_ALREADY_RECEIVED` — A batch was sent after `isLastBatch: true`. | Start a new job for additional data. |
| [7338](../../../foundations/error-codes.md#error-7338) | 400 | `BATCH_IMPORT_INVALID_KEY` — The `batchKey` is not recognised or is no longer active. | Use the key returned by the first batch. |
| [7340](../../../foundations/error-codes.md#error-7340) | 400 | `BATCH_IMPORT_VIEWID_MISMATCH` — The `batchKey` belongs to a different table. | Send every batch of a job to the same `<view-id>`. |
| [7512](../../../foundations/error-codes.md#error-7512) | 400 | `INVALID_DATE_FORMAT` — A date pattern could not be parsed. | Supply a valid pattern on the first batch. |
| [8079](../../../foundations/error-codes.md#error-8079) | 400 | `ATTRIBUTE_NOT_PRESENT_IN_JSON_CONFIGURATION` — A mandatory attribute is missing; on the first batch this is usually `importType`, `autoIdentify`, or `matchingColumns`. | The message names the attribute. |
| [8119](../../../foundations/error-codes.md#error-8119) | 400 | `INVALID_VALUE_FOR_ATTRIBUTE` — `importType`, `onError`, or a parsing attribute is outside its permitted set. | The message names the attribute and allowed values. |
| [8125](../../../foundations/error-codes.md#error-8125) | 400 | Callback URL is malformed, unreachable, or private. | See [The `callbackUrl` Attribute](overview.md#the-callbackurl-attribute). |
| [8126](../../../foundations/error-codes.md#error-8126) | 400 | Callback URL is malformed, unreachable, or private. | See [The `callbackUrl` Attribute](overview.md#the-callbackurl-attribute). |
| [8127](../../../foundations/error-codes.md#error-8127) | 400 | Callback URL is malformed, unreachable, or private. | See [The `callbackUrl` Attribute](overview.md#the-callbackurl-attribute). |
| [8134](../../../foundations/error-codes.md#error-8134) | 400 | `ASYNC_IMPORT_LIMIT_EXCEEDED` — The maximum number of simultaneous import jobs is in progress. | Wait for a running job to finish. |
| [8148](../../../foundations/error-codes.md#error-8148) | 400 | Separator configuration errors. | See [Number Separator Values](overview.md#number-separator-values). |
| [8149](../../../foundations/error-codes.md#error-8149) | 400 | Separator configuration errors. | See [Number Separator Values](overview.md#number-separator-values). |
| [8504](../../../foundations/error-codes.md#error-8504) | 400 | `LESS_THAN_MIN_OCCURANCE` — `CONFIG` was not sent, or `batchKey` is missing. | Every batch must carry a CONFIG containing `batchKey`. |
| [8535](../../../foundations/error-codes.md#error-8535) | 401 | `INVALID_OAUTHTOKEN` — Invalid or expired OAuth token. | Provide a valid token with scope `ZohoAnalytics.data.create`. |

# Related

- [Asynchronous & Batch Data Import overview](overview.md) - concepts, limits and behaviours shared by this API group.
- [Data Operations](../overview.md) - the parent API domain.
- [Request conventions](../../../foundations/request-conventions.md), [Response envelope](../../../foundations/response-envelope.md), [Error code catalog](../../../foundations/error-codes.md).
- [OAuth scopes](../../../foundations/oauth-scopes.md), [Roles & permissions](../../../foundations/roles-and-permissions.md), [Permission matrix](../../../foundations/permission-matrix.md).
- Other endpoints in this group: [Create Import Job for a New Table (Asynchronous)](create-import-job-new-table.md), [Create Import Job for an Existing Table (Asynchronous)](create-import-job-existing-table.md), [Batch Import Data into New Table](batch-import-new-table.md), [Get Import Job Details](get-import-job-details.md).
- [SDK examples](../../../sdk-examples/data-operations/async-data-import/batch-import-existing-table.md).
- [API units](../../../foundations/api-units.md) - unit cost, unit categories and frequency limits for every endpoint.
