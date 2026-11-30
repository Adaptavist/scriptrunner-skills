# Bitbucket Cloud

What a script meets at run time when it calls Bitbucket Cloud, its Pipelines above all. Snapshot 2026-11-25, read from `@managed-api/bitbucket-cloud-v2-core` 2.5.0 and Bitbucket's REST reference, with one agent's notes from 2026-11-17. Load this file only when a script calls Bitbucket Cloud's API. Authorizing the connector is `references/connector-setup/bitbucket-cloud.md`; registering the webhook is `references/event-listener-setup/bitbucket-cloud.md`.

## The vendor API

- Every 2.0 request starts with the `/2.0` prefix (https://developer.atlassian.com/cloud/bitbucket/rest/intro/). The connection's managed `fetch` takes the path after the host, so write `BitbucketCloud.fetch('/2.0/repositories/<workspace>/<repo>')`. Reported by an agent on 2026-11-17, not in Bitbucket's docs: a path without the prefix answered 403, not 404, which reads like a permission problem.
- A pipeline step's log is `GET /2.0/repositories/{workspace}/{repo_slug}/pipelines/{pipeline_uuid}/steps/{step_uuid}/log`, the raw log file. Once the step has finished, Bitbucket answers with a 307 to where the log is stored. A run is normally handed the log, the redirect followed for it. A run whose access is limited by an access policy (`references/access.md`, Runtime access) is handed the 307 itself: read its `Location` header and request that URL with global `fetch`, a call checked like any other, so its host needs a Fetch API destination and a `runtime:call` rule. Reported by an agent on 2026-11-17, not in Bitbucket's docs: the default `Accept` header got a 406, and `Accept: application/octet-stream` got the log.
- A step's test reports are `.../steps/{step_uuid}/test_reports` and `.../test_reports/test_cases`. Reported by an agent on 2026-11-17: each call took 10 to 15 seconds and now and then answered 504. Retry a 504 a bounded number of times, and keep the number of calls inside the run's time limit.

Source for the paths: https://developer.atlassian.com/cloud/bitbucket/rest/api-group-pipelines/

## The Managed API

`@managed-api/bitbucket-cloud-v2-sr-connect`. Its methods send `/2.0/...` paths themselves. It has no method for the step log or the test reports, so those go through the connection's managed `fetch` with the full `/2.0` path.

## Event types

Nothing beyond `references/event-listener-setup/bitbucket-cloud.md` is known.

## Verify before trusting

- A method or a path: `grep -n "pipelines" node_modules/@managed-api/bitbucket-cloud-v2-core/index.js`.
- The step log and test report calls: one probe each, logging the status and the `content-type` of the answer.
