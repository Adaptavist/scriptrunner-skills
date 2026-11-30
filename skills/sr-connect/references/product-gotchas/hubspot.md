# HubSpot

What a script meets at run time when it calls HubSpot's CRM API. HubSpot is not an app in `app list`: reach it through a Generic connector holding a HubSpot access token as a header, and call it with the connection's managed `fetch`. Snapshot 2026-11-25, from HubSpot's developer docs and agents' notes from 2026-11-16 and 2026-11-23. Load this file only when a script calls HubSpot.

## The vendor API

- Pipeline and stage IDs differ per account. A ticket is created with the internal IDs of its pipeline and status (https://developers.hubspot.com/docs/api-reference/latest/crm/objects/tickets/guide), and `GET /crm/v3/pipelines/tickets` lists the account's pipelines with their stages. Read them in a probe and keep the ones the user picks as parameters. Reported by an agent on 2026-11-16: pipeline `"0"` and stage `"1"`, the values in HubSpot's examples, did not exist in one account, and the create answered 400 `INVALID_OPTION` listing the valid IDs.
- A merged-away record still answers. Fetching a record by an ID that was merged into another returns the merged record, under its own ID (https://web.archive.org/web/20260118074907/https://developers.hubspot.com/changelog/updated-merge-functionality-for-contacts-and-companies). Reported by an agent on 2026-11-23: a `GET` or batch read of a merged-away company ID answered 200 with the surviving company's `id`. Compare the `id` that comes back with the one you asked for before treating the answer as that record; the old IDs are in the record's `hs_merged_object_ids`.
- CRM search filters on associations with the pseudo-property `associations.{objectType}`, `associations.company` for example (https://developers.hubspot.com/docs/api-reference/latest/crm/search-the-crm). Reported by an agent on 2026-11-23: with the `IN` operator and several company IDs it returned the union.

## The Managed API

None. Use the Generic connector's managed `fetch`; paths start at the host, `/crm/v3/...`, with the base URL `https://api.hubapi.com`.

## Event types

None known. HubSpot is not a listener type.

## Verify before trusting

- The pipelines: one probe reading `/crm/v3/pipelines/tickets` before the first create.
- A lookup by a stored ID: log the requested and the returned `id` side by side once.
