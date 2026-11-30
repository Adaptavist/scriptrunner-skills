# ServiceNow

What a script meets at run time when it calls ServiceNow or handles its events. Snapshot 2026-11-25, read from `@managed-api/service-now-sr-connect` 2.1.0 and `@sr-connect/servicenow`, ServiceNow's API reference and one agent's notes from 2026-11-17. Load this file only when a script calls ServiceNow's API or handles its events. Authorizing the connector is `references/connector-setup/servicenow.md`; setting up the outbound REST message is `references/event-listener-setup/servicenow.md`.

## The vendor API

- A Table API query that matches nothing is a 404 on version 1 of the API. ServiceNow's reference says version 1 answers 404 to a valid query with no results, and the latest version 200 with an empty `result` (https://www.servicenow.com/docs/r/api-reference/rest-apis/c_TableAPI.html). The Managed API calls `/api/now/v1/table/...`, so an empty lookup through it answers 404 "No Record found", and `Table.getRecords` throws `NotFoundError`. Treat only that 404 as an empty result, where the lookup may match nothing: check that the error's response body says "No Record found" before answering `{ result: [] }`, in a `catch` around the call or in the lookup's `errorStrategy.handleHttp404Error`, and let any other 404 propagate (`continuePropagation()` in the handler). An unconditional `handleHttp404Error: () => ({ result: [] })` also turns a misconfigured call into an empty table, and a sync then carries on as if nothing matched.
- `getJournalEntry` returns entries headed by the field's label, a timestamp and the user, separated by `"\n\n"` (https://www.servicenow.com/docs/r/xanadu/api-reference/server-api-reference/c_GlideElementAPI.html). The label is the instance's own: reported by an agent on 2026-11-17, additional comments were headed "(Comments)", not "(Additional comments)", and work notes "(Work notes)". Match on the label the instance uses.
- Reported by an agent on 2026-11-17, not confirmed in ServiceNow's docs: the `close_code` values differ per instance ("Solution provided" was missing on one), and the choices for an incident's urgency, impact and priority sat in `sys_choice` under `name=task`, not `incident`. Read `sys_choice` for the field before choosing a value.

The multipart attachment upload, `POST /api/now/v1/attachment/upload`, takes the file in a form field named `uploadFile`. A stored body sent with `x-stitch-stored-body-id` goes out under the field name `file` unless told otherwise, so add `x-stitch-stored-body-form-data-file-identifier: uploadFile`. The header table is under Fetch in `references/scripting.md`.

## The Managed API

`@managed-api/service-now-sr-connect`, types in `@managed-api/service-now-core`. The events library is spelled `@sr-connect/servicenow`, without the hyphen; both names are right. `Attachment.uploadMultipartFile` builds the `uploadFile` field itself, and `Attachment.uploadBinaryFile` is the raw-body variant; both hold the file in memory, so a large attachment goes through the stored-body route above.

## Event types

`@sr-connect/servicenow/events` exports one type, `ServiceNowGenericEvent`, which is `any`. The sender defines the payload: a business rule's REST message posts whatever its script builds, and there is no seeded sample. Log one real event and type the body from it.

## Verify before trusting

ServiceNow's Attachment API documentation for the field name, and `node_modules/@managed-api/service-now-core/index.js` for what the Managed API sends.
