# Atlassian Jira Work Item List Endpoints Deprecation

- Platform: cloud
- Space: SR4JC
- Hierarchy: Release Notes > Breaking Changes
- Doc ID: doc-sr4jc-bb200333-4112-4da3-8fce-208d8c293a15-57fb8acec2859199
- Source: https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#atlassian-3nchxxrb--en

Atlassian has announced the deprecation of eight Jira Software REST endpoints that list work items for a board, sprint, epic, or backlog. Any scripts that use these endpoints in ScriptRunner features such as Script Console, Script Listeners, Scheduled Jobs, Scripted Fields, Behaviors, or Workflows will stop working and return the message `410 Gone`. For more details, refer to Atlassian's announcement in [CHANGE-3193](https://developer.atlassian.com/changelog/#CHANGE-3193).

Date of deprecation: January 30th, 2027

Each endpoint has a replacement at the same path under `` `/rest/software/1.0` ``. The replacement endpoints use different pagination, so you must update both the script URL and the script logic.

To identify affected scripts, search for `/rest/agile`. A script is affected if it calls any path listed in the table below. Manually review any script that constructs the path from variables.

Only the work item list endpoints are changing. All other `/rest/agile` endpoints remain the same, including those used to retrieve boards and sprints, move work items to a sprint or backlog, and rank them.

## Deprecated endpoints and their replacements

| Deprecated endpoints | Replacement |
| --- | --- |
| `GET /rest/agile/1.0/board/{boardId}/issue` | `GET /rest/software/1.0/board/{boardId}/issue` |
| `GET /rest/agile/1.0/board/{boardId}/backlog` | `GET /rest/software/1.0/board/{boardId}/backlog` |
| `GET /rest/agile/1.0/board/{boardId}/epic/{epicId}/issue` | `GET /rest/software/1.0/board/{boardId}/epic/{epicId}/issue` |
| `GET /rest/agile/1.0/board/{boardId}/epic/none/issue` | `GET /rest/software/1.0/board/{boardId}/epic/none/issue` |
| `GET /rest/agile/1.0/board/{boardId}/sprint/{sprintId}/issue` | GET /rest/software/1.0/board/{boardId}/sprint/{sprintId}/issue |
| `GET /rest/agile/1.0/epic/{epicIdOrKey}/issue` | `GET /rest/software/1.0/epic/{epicIdOrKey}/issue` |
| `GET /rest/agile/1.0/epic/none/issue` | GET /rest/software/1.0/epic/none/issue |
| `GET /rest/agile/1.0/sprint/{sprintId}/issue` | GET /rest/software/1.0/sprint/{sprintId}/issue |

### Behavior changes in replacement endpoints

Token-based pagination. The new endpoints ignore `` `startAt` `` and always return the first page. Each response includes a `` `nextPageToken` ``; pass it in the next request to retrieve the next page. The last page has `` i`sLast: true` `` and no token. You can no longer jump directly to a page or fetch pages in parallel. If you only change the URL in an existing `` `startAt` ``\-based loop, the script fails when it reads `total`.

No total field. The response no longer includes the total number of matching work items. To count work items, use HAPI's ``` `` `Issues.count()` `` ``` with JQL, as shown below.

Possible delay in recent changes. Work items that were just created or moved may not appear immediately. If a script must include specific issues, pass their IDs in the `` `reconcileIssues` `` parameter, up to 50. Repeat the parameter once for each ID, for example `` .`queryString('reconcileIssues', ['10001', '10002'])` ``. A comma-separated list is rejected.

Note:

The "Sum story points below epic" scripted field template calls GET /rest/agile/1.0/epic/{key}/issue. Each field you created from the template keeps its own copy of the script. Updating the template does not change those fields. Rewrite those fields as shown in Total a field across the work items in an epic.

## Rewrite your scripts

Each list includes one recommended rewrite. It uses HAPI when a HAPI call already exists for that list, and Unirest when it does not. HAPI is ScriptRunner's Groovy API for Jira. It uses JQL for searching and handles pagination for you, so the script does not need to call the `/rest/agile or /rest/software endpoints`.

| Work item list | Rewrite with |
| --- | --- |
| `sprint/{sprintId}/issue` | HAPI:`Issues.search("sprint = 123")` |
| `epic/{epicIdOrKey}/issue` | HAPI:`Issues.getByKey('TEST-1').getStories()` |
| `board/{boardId}/sprint/{sprintId}/issue` | HAPI:`Issues.search("sprint = 123")` |
| `board/{boardId}/issue` | Unirest |
| `board/{boardId}/backlog` | Unirest |
| `board/{boardId}/epic/{epicId}/issue` | Unirest |
| `epic/none/issue` and `board/{boardId}/epic/none/issue` | Unirest |

### Work items in a sprint

Replaces `GET /rest/agile/1.0/sprint/{sprintId}/issue` and `GET /rest/agile/1.0/board/{boardId}/sprint/{sprintId}/issue`.

Before

```
def sprintId = 123
def keys = []
def startAt = 0
def total = 0

do {
    def response = get("/rest/agile/1.0/sprint/${sprintId}/issue")
        .queryString('startAt', startAt)
        .queryString('maxResults', 50)
        .asObject(Map)
    assert response.status == 200

    def page = response.body
    keys.addAll(page.issues*.key)
    total = page.total as int
    startAt += page.issues.size()
} while (startAt < total)

keys
```

After

```
def sprintId = 123

Issues.search("sprint = ${sprintId}").collect { it.key }
```

To count the work items in the sprint, replacing `total`:

```
Issues.count("sprint = 123")
```

The search returns every work item in the sprint, including those hidden by a board's filter. If you need the board's filter applied, use the Unirest loop under A board's work items, its backlog, and work items without an epic with the path `board/{boardId}/sprint/{sprintId}/issue`.

### Work items in an epic

Replaces `GET /rest/agile/1.0/epic/{epicIdOrKey}/issue.`

Before

```
def response = get('/rest/agile/1.0/epic/TEST-1/issue')
    .asObject(Map)
assert response.status == 200

response.body.issues*.key
```

After

```
def epic = Issues.getByKey('TEST-1')

epic.getStories().collect { it.key }
```

`getStories()` returns every work item whose parent is the epic. It runs the JQL `parent = TEST-1`, which you can also pass to `Issues.search() or Issues.count()`.

### Total a field across the work items in an epic

This rewrite suits a scripted field on the epic, like those made from the "Sum story points below epic" template. Replace Story Points with the name of your story points field.

Before

```
def response = get("/rest/agile/1.0/epic/${issue.key}/issue")
    .queryString('fields', 'customfield_10016')
    .asObject(Map)
assert response.status == 200

response.body.issues.sum { it.fields.customfield_10016 ?: 0 }
```

After

```
def epic = Issues.getByKey(issue.key as String)

epic.getStories().sum { it.getCustomFieldValue('Story Points') ?: 0 } ?: 0
```

The old script reads only the first page of results. The HAPI version reads every child work item.

### A board's work items, its backlog, and work items without an epic

HAPI has no call for these lists today, so the rewrite uses Unirest. Change the path to /`rest/software/1.0` and replace the `startAt` loop with a `nextPageToken` loop. The example lists a board's work items. The same loop works for `board/{boardId}/backlog`, `board/{boardId}/epic/{epicId}/issue`, `epic/none/issue` and `board/{boardId}/epic/none/issue`. In `board/{boardId}/epic/{epicId}/issue`, `epicId` is the epic's numeric ID, not its key.

Before

```
def boardId = 1
def keys = []
def startAt = 0
def total = 0

do {
    def response = get("/rest/agile/1.0/board/${boardId}/issue")
        .queryString('startAt', startAt)
        .queryString('maxResults', 50)
        .queryString('fields', 'summary,status')
        .asObject(Map)
    assert response.status == 200

    def page = response.body
    keys.addAll(page.issues*.key)
    total = page.total as int
    startAt += page.issues.size()
} while (startAt < total)

keys
```

After

```
def boardId = 1
def keys = []
String nextPageToken = null

do {
    def request = get("/rest/software/1.0/board/${boardId}/issue")
        .queryString('maxResults', 50)
        .queryString('fields', 'summary,status')
    if (nextPageToken) {
        request.queryString('nextPageToken', nextPageToken)
    }
    def response = request.asObject(Map)
    assert response.status == 200

    def page = response.body
    keys.addAll(page.issues*.key)
    nextPageToken = page.nextPageToken
} while (nextPageToken)

keys
```

The loop ends when a response carries no `nextPageToken`.

### Rewrite using Unirest (for maintaining legacy code)

We recommend HAPI where possible. If you want closer control of the request, use the following for sprint and epic lists.

Without pagination

If the script only needs the first page, change the path.

```
def sprintId = 123

def response = get("/rest/software/1.0/sprint/${sprintId}/issue")
    .queryString('maxResults', 50)
    .queryString('fields', 'summary,status')
    .asObject(Map)
assert response.status == 200

response.body.issues*.key
```

Handling pagination

Replace the `startAt` loop with a `nextPageToken` loop. For an epic, use the path `/rest/software/1.0/epic/{epicIdOrKey}/issue`.

```
def sprintId = 123
def keys = []
String nextPageToken = null

do {
    def request = get("/rest/software/1.0/sprint/${sprintId}/issue")
        .queryString('maxResults', 50)
        .queryString('fields', 'summary,status')
    if (nextPageToken) {
        request.queryString('nextPageToken', nextPageToken)
    }
    def response = request.asObject(Map)
    assert response.status == 200

    def page = response.body
    keys.addAll(page.issues*.key)
    nextPageToken = page.nextPageToken
} while (nextPageToken)

keys
```

Note:

For the parameters and response fields of each endpoint, refer to Atlassian's [Jira Software Cloud REST API](https://developer.atlassian.com/cloud/jira/software/rest/intro/)documentation.
