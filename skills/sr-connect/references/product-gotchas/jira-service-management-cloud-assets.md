# Jira Service Management Cloud Assets

What a script meets at run time when it calls Assets in Jira Service Management Cloud, its external import above all. Snapshot 2026-11-25, read from `@managed-api/jira-service-management-cloud-assets-core` 2.2.0 and Atlassian's Assets REST reference, with agents' notes from 2026-11-10 and 2026-11-11. Load this file only when a script calls Assets. Authorizing the connector is `references/connector-setup/jira-service-management-cloud-assets.md`.

## The vendor API

- An object reference attribute, `type` 1, needs `typeValue`, the referenced object type's ID, and `additionalValue`, a reference type's ID (https://developer.atlassian.com/cloud/assets/rest/api-group-objecttypeattribute/). Reported by an agent on 2026-11-10: leaving `additionalValue` out answered 400 with empty `errorMessages` and `errors`. List the reference types with `GET /config/referencetype`, passing `objectSchemaId` for the schema's own (https://developer.atlassian.com/cloud/assets/rest/api-group-config/). The same agent found that a new schema already has default reference types, such as "Dependency".
- Reported by an agent on 2026-11-10, not in Atlassian's docs: creating a schema with an 83-character `description` answered 400 `i18n.constraint.violation.ObjectSchemaBean.Size.description`, and a short one worked. The exact cap was not measured; keep descriptions short.
- The external import works from links. `GET https://api.atlassian.com/jsm/assets/v1/imports/info`, called with the import's token, returns the links for each step, the `mapping` link among them: `PUT` it for the first schema and mapping, `PATCH` it for later changes. Atlassian says the links go only with the token that obtained them and are not to be stored or changed (https://developer.atlassian.com/cloud/assets/imports-rest-api-guide/workflow/). The guide's links have the shape `https://api.atlassian.com/ex/jira/{cloudId}/jsm/assets/workspace/...`. Reported by an agent on 2026-11-11: older examples show `https://api.atlassian.com/jsm/assets/workspace/...`. Call whatever `imports/info` returns, never a URL you built.

## The Managed API

`@managed-api/jira-service-management-cloud-assets-sr-connect`. Version 2.2.0 has no method for reference types and none for the external import beyond `Import.startImport`, which starts an import that is already configured. The two gaps take different credentials:

- Reference types are an Assets REST API call. Make it with the connection's managed fetch (`references/scripting.md`, the tier after a method), which carries the connector's Assets authorization. The import token does not authorize it.
- The external import's links are the Imports API, and only the import token authorizes them. Those calls go through raw `fetch` to `api.atlassian.com`, so they need a Fetch API destination for `api.atlassian.com` on the team's Egress Firewall; see Egress Firewall in `references/cli-workflow.md`. Send the token as a `Bearer` header, and keep it in a PASSWORD parameter: the value reaches the URL and headers of any call, as Parameters in `references/scripting.md` says.

## Event types

None. Assets has no listener type.

## Verify before trusting

- The method list: `grep -n "Alternative usage" node_modules/@managed-api/jira-service-management-cloud-assets-core/index.d.ts`. A newer version may add reference types or the external import; check `package list-npm-versions @managed-api/jira-service-management-cloud-assets-sr-connect`.
- The import links: log which link names `imports/info` returns, such as `mapping`, once before building on them, never the links themselves. Atlassian says they are not to be stored, and an invocation log stores them.
