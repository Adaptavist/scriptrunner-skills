# Jira Service Management Cloud

What a script meets at run time when it calls Jira Service Management Cloud. Snapshot 2026-11-25, from Atlassian's REST reference and one agent's notes from 2026-11-05. Load this file only when a script calls Jira Service Management Cloud's API; for the Jira platform calls it shares, load `jira-cloud.md` beside it. Authorizing the connector is `references/connector-setup/jira-service-management-cloud.md`.

## The vendor API

What the connector's account may see decides what comes back, and the two APIs say so differently:

- `GET /rest/servicedeskapi/request/{issueIdOrKey}` needs permission to access the service desk, and a customer sees only the requests they raised or take part in (https://developer.atlassian.com/cloud/jira/service-desk/rest/api-group-request/). Reported by an agent on 2026-11-05, not confirmed in Atlassian's docs: an OAuth account that was not an agent of the project got 403 "You do not have permission to view this request".
- `/rest/api/3/search/jql` returns only the issues the account may browse, and has no 403 (https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-issue-search/). For an account without access the answer is 200 with an empty `issues`, which looks like a search that matched nothing.

So before reading an empty search as "no matches", check that the account that authorized the connector is an agent of the service project. An empty search is not proof of missing access either: an issue created moments ago can be absent from search results until Jira has indexed it (same reference). Read it by key, or search again shortly, before concluding the account cannot see it.

## The Managed API

`@managed-api/jira-service-management-cloud-sr-connect`. Nothing beyond its typings is known.

## Event types

Events arrive through Jira Cloud webhooks; see `references/event-listener-setup/jira-service-management-cloud.md`.

## Verify before trusting

One probe that reads a request you know exists through the connection, by key. A 403 there means the account lacks access, not that the data is missing. An empty search for a key you know is not enough on its own: the issue may not be indexed yet, so read it by key before concluding the account cannot see it.
