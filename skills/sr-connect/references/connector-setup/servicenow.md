# ServiceNow

Authorized in a browser through OAuth 2.0 with an inbound integration ("OAuth - Authorization code grant") the user creates in their ServiceNow instance's Machine Identity Console. One method. Snapshot 2026-12-11 from the web application's setup dialog, whose labels were checked against a ServiceNow instance on 2026-12-11; earlier cross-check 2026-09-15 against https://www.servicenow.com/docs/bundle/zurich-platform-security/page/administer/security/task/t_CreateEndpointforExternalClients.html.

## Before you hand over

`connector create --team <teamId> --app-id <id> --name <name> --api-connection-type-id <id> --listener-type-id <id>`, IDs from `app list`; the app has one of each. Then `authorizationUrl`. `connector get` reports `baseUrl`, the instance, once authorized; a sub-production instance carries its suffix in the host (`<name>dev`, `<name>test`), which is how to tell them apart. Creating the integration needs the `admin` or `oauth_admin` role.

## The dialog

"Configure Connector", steps "Add ServiceNow Instance URL", "Create Application in ServiceNow", "Enter New Application Details", "Authorize". Inputs: the instance URL, "Client ID", "Client Secret". Read-only, with copy buttons: "Name" `ScriptRunnerConnect`, the "Redirect URLs", "Refresh token lifespan (seconds)" `2000000000`, and a "Logo URL" pointing at the platform's logo.

## Steps

1. Open `authorizationUrl`, sign in. "Enter the ServiceNow URL", `https://` required. "Next".
2. "Create Application in ServiceNow". The dialog says "If you already have an application, skip the steps below and click next".
3. "Visit the ServiceNow Inbound Integrations page, click New integration then select OAuth - Authorization code grant." The dialog links `<instance>/now/machine-identity-console/inbound-integrations/welcome`.
4. "Copy the values below into the form.": "Name" `ScriptRunnerConnect`; "Provider name", required, any value; "Redirect URLs" the value the dialog shows; under "Advanced options", "Refresh token lifespan (seconds)" `2000000000`, which is the longest ServiceNow allows and is what keeps the connector authorized without a periodic re-authorization, and "Logo URL" as the dialog shows, optional. ServiceNow fills "Client ID" and "Client secret" when the form opens.
5. "Under Auth scope, untick Allow access only to APIs in selected scope, or select an auth scope that includes every API your scripts call." With the box ticked and no auth scope, the connector reaches "Authorized" but every API call fails with 403 "Access to unscoped api is not allowed."; with a scope, a call to an API outside it fails the same way.
6. "Click Save." With no auth scope selected, ServiceNow asks to confirm; "Skip for now".
7. "Enter New Application Details": on the saved record, copy "Client ID", then "Copy the Client secret into the form below." "Next".
8. "Authorize": "To access information in ServiceNow you need to authorize our app to be able to make requests on your behalf." A consent window opens on the instance; sign in as the user the integration should act as, "Allow".

## After the callback

The consent window is closed by the web application after 100 seconds and the run is reported as "Authorization cancelled."; start "Authorize" again if it does. When ServiceNow answers in time, the dialog closes and the connector reads "Authorized". No further confirmation. Read `connector get` back for `authorized: true` and `baseUrl` naming the intended instance.

## Fixed-key alternative through a Generic connector

Basic authentication with an instance user, ideally a dedicated integration user with the `web_service_access_only` flag and the roles the tables need. Generic connector: base URL the instance, `--basic-auth-username <user>` with the password in `SR_CONNECT_CLI_BASIC_AUTH_PASSWORD`. Build `ServiceNowApi` from `@managed-api/service-now-sr-connect` on the Generic connection as `references/scripting.md` shows. Costs: a password in a connector, the instance's password policy deciding when it stops working, and a connector that reads as Generic. It is the route when nobody with `oauth_admin` will create the endpoint.

## Expiry and re-authorization

Re-authorize at `authorizationUrl`. With the lifespan in step 4 the refresh token outlives everything else; the connector stops working when the integration record is deactivated, its secret regenerated, or the authorizing user locked out. The instance's "Access token lifespan (seconds)" (default 1800) is handled by the platform's refresh and needs no change.

Re-authorizing against the same instance keeps the connector's Egress Firewall approval; another host or port withdraws it in every team until an admin approves it again, and in a team over its connections allowance nobody can.

## Known differences from the dialog

None at the snapshot date.

## Verify before trusting

The instance host against the environment the integration targets, dev, test or production; that the authorizing user in step 8 has the roles the integration's tables need, since ServiceNow answers 403 per table; and the refresh lifespan entered, because the default when the field is left alone is 8,640,000 seconds, 100 days, after which the connector silently needs re-authorizing.
