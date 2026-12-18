# Breaking Changes

- Platform: cloud
- Space: SR4JC
- Hierarchy: Release Notes
- Doc ID: doc-sr4jc-0b5c75ba-781a-4455-b63c-a564621365b0-bb917bc5ad3a90d5
- Source: https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes

Learn about changes that may require updates to your existing implementations.

## Advance notice: Unirest library upgrade

### Upgrade overview

ScriptRunner currently uses a Unirest version based on the 2.2.10 release from 2018, which is no longer maintained. Kong Unirest is the actively maintained version today. Upgrading to it gives you:

-   Security: when a vulnerability is found in Kong Unirest, a fix is released and we can apply it. The old version no longer receives fixes.
    
-   Fewer outdated libraries: the old version sends requests through Apache HttpClient 4.5 and Apache HttpAsyncClient 4.1. HttpClient 4.5 now only receives fixes for security issues and major defects, and HttpAsyncClient 4.1 is no longer supported (see the [Apache project status](https://hc.apache.org/status.html)). The new version uses the HTTP client that is built into Java, so it is updated whenever Java is updated.
    
-   Reliability:because this version is maintained, we can apply bug fixes and keep supporting new Java versions.
    

Note: This upgrade is planned to take place in early 2027.

### What stays the same

-   Your existing Unirest code. Calls such as `get`, `post`, `put`, `delete`, `asString`, `asJson` and `asObject` work as they do today, and you don't need to change any imports.
    
-   Scripts that use Apache HttpClient directly, without passing it to Unirest. The Apache classes are still available to import.
    

### What you need to do

1.  Go to ScriptRunner > Deprecation Reports.
2.  Select the Unirest Upgrade tab.
3.  Review the listed scripts that could be affected and the reasons.
4.  Compare those scripts with the examples in [Move from Apache HttpClient to Java HttpClient](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__move-to-java-httpclient).
5.  Update any scripts that require changes.
6.  Apply the fixes we've outlined in the following sections. They work both before and after the upgrade, so you can make them now.

Note: The [deprecation report](deprecation-notices-overview/deprecation-reports.md) will soon flag any scripts that need updates, so you can focus only on those that require changes. We'll share more details in an upcoming announcement.

### Move from Apache HttpClient to Java HttpClient

Unirest doesn't send requests itself. It passes them to an HTTP client. Until now that was Apache HttpClient. Kong Unirest 4 only works with Java's own HTTP client, `java.net.http.HttpClient`, so your requests will go through that instead.

We've kept the old behaviour wherever we could. The differences below come from Java's client itself, and we can't hide them.

In the examples, Before is how ScriptRunner works today and After is how it will work after the upgrade.

| Change | Check your script if |
| --- | --- |
| [Status text](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__status-text) | It reads `statusText` |
| [Response header names](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__response-header-names) | It loops over response headers or compares their names |
| [Changing a response header](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__changing-a-response-header) | It removes or replaces response headers |
| [Request header names](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__request-header-names) | It sets `Content-Length`, or a header name with spaces or symbols |
| [Accented characters in a header value](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__accented-characters-in-a-header-value) | It sends characters such as `ë` in a header |
| [Cookies](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__cookies) | It sets a `Cookie` header |
| [Using your own Apache client](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__using-your-own-apache-client) | It calls `setHttpClient` or `setAsyncHttpClient` |
| [Async GET requests](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__async-get-requests) | It makes async GET or HEAD requests |
| [Async timeout messages](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__async-timeout-messages) | It reads the error message when an async request times out |
| [Async calls in parallel](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__async-calls-in-parallel) | It runs several async requests at once and depends on exactly when they time out |
| [Superclass of the response headers](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__superclass-of-the-response-headers) | It checks the superclass of the headers object |
| [Retries and the Retry-After header](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__retries-and-the-retry-after-header) | It sends requests that must not be sent twice |
| [Content-Length on GET requests](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__content-length-on-get-requests) | It calls a server or firewall with strict rules about headers |
| [100 Continue responses](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__continue-responses) | It sets an `Expect` header, or the server sends `100 Continue` |
| [Old-style cookies](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__old-style-cookies) | The server sends cookies in a `set-cookie2` header |
| [Invalid response headers](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__invalid-response-headers) | It relies on an error when the server sends a broken header |
| [Responses cut off part-way](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes#unirest-1gyrm3tq--en__responses-cut-off-part-way) | It reads the error message when a connection drops |

### Changes that depend on your script

The Unirest Upgrade tab shows which of your scripts use each of these features.

### Status text

`statusText` will no longer contain the exact text returned by the server. Instead, it will contain the standard text for the status code, or be empty if that code has no standard text.

```
def response = Unirest.get("https://partner.example.com/api").asString()
// The server answers "200 Partner OK"
response.statusText   // Before: "Partner OK"
                      // After:  "OK"
// The server answers "299 Custom Success"
response.statusText   // Before: "Custom Success"
                      // After:  ""
```

What to do: check `response.status`, which is the number, instead of the text.

### Response header names

The capitalisation of a response header name may differ from what the server sent. Each part of the name will start with a capital letter and the rest will be lowercase, so `X-RateLimit-Remaining` becomes `X-Ratelimit-Remaining` and `ETag` becomes `Etag`.

```
// The server sends "X-RateLimit-Remaining: 42"
def headers = Unirest.get("https://partner.example.com/api").asString().headers
// Getting a header by its name still works
headers.getFirst("X-RateLimit-Remaining")   // Before: "42"
                                            // After:  "42"
// Comparing names yourself can stop working
headers.find { it.key == "X-RateLimit-Remaining" }?.value   // Before: ["42"]
                                                            // After:  null
```

If a server sends the same header name with different capitalisation, those headers will be merged into a single header that has multiple values.

```
// The server sends "X-Partner-ID: first" and "x-partner-id: second"
headers.getFirst("x-partner-id")   // Before: "second"
                                   // After:  "first"
headers.get("x-partner-id")        // Before: ["second"]
                                   // After:  ["first", "second"]
```

What to do: get headers with `getFirst`, or ignore capital letters when you compare names.

```
headers.find { it.key.equalsIgnoreCase("X-RateLimit-Remaining") }?.value   // ["42"] before and after
```

### Changing a response header

Some ways of removing or replacing a response header can fail if the header name uses different capital letters. This matters when your script removes a header and then forwards the rest to another system, because the header might still be included.

```
// The server sends "X-RateLimit-Remaining: 42"
headers.keySet().remove("X-RateLimit-Remaining")    // Before: the header is removed
                                                    // After:  the header stays
headers.replace("X-RateLimit-Remaining", ["0"])     // Before: the value is replaced
                                                    // After:  the value stays "42"
```

What to do: use `remove` and `put` on the headers themselves.

```
headers.remove("X-RateLimit-Remaining")
headers.put("X-RateLimit-Remaining", ["0"])
```

### Request header names

A header name that isn't valid in HTTP will throw an exception before the request is sent. This includes names with spaces or characters such as `@`, `(`, `)`, and `/`. Manually setting `Content-Length` will also throw an exception.

```
Unirest.get("https://partner.example.com/api").header("X Custom", "value").asString()
// Before: the request is sent
// After:  UnirestException: invalid header name: "X Custom"
Unirest.get("https://partner.example.com/api").header("Content-Length", "0").asString()
// Before: the request is sent
// After:  UnirestException: restricted header name: "Content-Length"
```

What to do: use only letters, numbers, hyphens and underscores in header names, for example `X-Custom`. Remove any line that sets `Content-Length`, because it is added for you.

### Accented characters in a header value

Characters such as `ë`, `é` and `ü` will be sent as `?`.

```
Unirest.get("https://partner.example.com/api").header("X-Name", "Zoë").asString()
// The server receives
//   Before: "X-Name: Zoë"
//   After:  "X-Name: Zo?"
```

What to do: remove the accents, or encode the value if the server can decode it.

```
Unirest.get("https://partner.example.com/api")
    .header("X-Name", URLEncoder.encode("Zoë", "UTF-8"))   // sends "Zo%C3%AB"
    .asString()
```

### Cookies

If your script sets a `Cookie` header and the server has already set its own cookie, both cookies will be combined into a single `Cookie` header instead of being sent as two separate headers.

```
// An earlier response from this server set the cookie "session=stored"
Unirest.get("https://partner.example.com/api").header("Cookie", "theme=dark").asString()
// The server receives
//   Before: "Cookie: theme=dark" and "Cookie: session=stored"
//   After:  "Cookie: theme=dark; session=stored"
```

What to do:usually nothing, because a single header is the standard format. If the server has a custom way of reading cookies, check that it accepts this format.

### Using your own Apache client

You will no longer be able to give Unirest your own Apache client.

```
import org.apache.http.impl.client.HttpClients
Unirest.setHttpClient(HttpClients.custom().build())
// Before: later requests go through this client
// After:  UnsupportedOperationException: setHttpClient is not supported
```

This also affects:

-   `Unirest.setAsyncHttpClient`, which will throw the same exception.
-   `Options.setOption(Option.HTTPCLIENT, client)`, which won't throw an exception, but your client won't be used.
-   `ClientFactory.getHttpClient()`, which will return `null`.
-   Interceptors added with `Options.addInterceptor`. They can still add headers, but they can't change the URL or read the request body.

What to do: use the Unirest settings for timeouts, redirects and proxies.

```
import io.github.openunirest.http.options.Options
import org.apache.http.HttpHost
Unirest.setTimeouts(5000, 30000)                            // time to connect, and time to wait for data, in milliseconds
Options.followRedirects(false)                              // don't follow redirects
Unirest.setProxy(new HttpHost("proxy.example.com", 8080))   // send requests through a proxy
```

If you need something else, such as your own TLS certificates, call the server with Java's `java.net.http.HttpClient` directly instead of Unirest.

### Async GET requests

If the server closes the connection without answering an async `GET` or `HEAD` request, Unirest will send the request a second time. Your script still receives the same exception as before.

```
// The server closes the connection without answering
Unirest.get("https://partner.example.com/api").asStringAsync().get()
// Before: the server receives 1 request, and the script gets a ConnectionClosedException
// After:  the server receives 2 requests, and the script gets a ConnectionClosedException
```

What to do: check that the request is safe to send twice.

### Async timeout messages

When an async request times out, the error message will change, but the exception type will remain the same.

```
import java.util.concurrent.ExecutionException
try {
    Unirest.get("https://partner.example.com/api").asStringAsync().get()
} catch (ExecutionException e) {
    e.cause.message   // Before: "30000 milliseconds timeout on connection http-outgoing-3 [ACTIVE]"
                      // After:  starts with "Read timed out"
}
```

What to do: check the type of the exception instead of its message.

```
if (e.cause instanceof SocketTimeoutException) {
    // the request timed out
}
```

### Async calls in parallel

When several async requests run at the same time, each request now has its own independent timeout. One request no longer affects when another one times out.

```
def orders = Unirest.get("https://partner.example.com/orders").asStringAsync()
def users = Unirest.get("https://partner.example.com/users").asStringAsync()
// Before: activity on one request could make the other time out slightly earlier
// After:  each request is timed on its own
```

What to do: nothing, unless your script depends on exactly when a request times out.

### Superclass of the response headers

The response headers will still be a `HashMap`, but there will be another class in between.

```
headers.getClass().superclass == HashMap   // Before: true
                                           // After:  false
```

What to do: use `headers instanceof Map`, which is true before and after.

### Changes that depend on the server

TThese changes depend on how the server you call behaves. Any script that makes HTTP requests could be affected, and we can't list those scripts in the report. We don't expect them to affect requests to Jira or Confluence, except for the last change.

### Retries and the Retry-After header

When a server returns certain errors, such as `429` or `503`, ScriptRunner waits and then sends the request one more time. The server can tell ScriptRunner how long to wait in a `Retry-After` header. Today, ScriptRunner only recognises some spellings of that header name. After the upgrade, it will recognise all spellings, regardless of capitalisation. This can change how long ScriptRunner waits and whether it retries the request.

```
Unirest.post("https://partner.example.com/orders").body(payload).asString()
// The server answers 429 with "RETRY-AFTER: 3"
//   Before: the request is sent again after 1 second
//   After:  the request is sent again after 3 seconds
// The server answers 429 with "RETRY-AFTER: 0"
//   Before: the request is sent again after 1 second
//   After:  the request isn't sent again, and the script gets the 429
// The server answers with a non-standard status of 530 or above, with "Retry-After: 1"
//   Before: the request isn't sent again, and the script gets the error
//   After:  the request is sent again after 1 second
```

What to do: if a request must never be sent twice, for example because it creates an order, turn these retries off while you send it.

```
import io.github.openunirest.http.options.Options
Options.disableAutomaticRetry()
try {
    Unirest.post("https://partner.example.com/orders").body(payload).asString()
} finally {
    Options.enableAutomaticRetry()
}
```

### Content-Length on GET requests

`GET` requests will carry a `Content-Length: 0` header.

```
Unirest.get("https://partner.example.com/api").asString()
// The server receives
//   Before: no Content-Length header
//   After:  "Content-Length: 0"
```

What to do:usually nothing. If a server or firewall rejects the request, ask its administrators to allow the `Content-Length` header on `GET` requests.

### 100 Continue responses

A server can send a `100 Continue` response before sending its real answer. In that case, the script receives the `100` status, and the real answer appears in the response body as plain text.

```
// The server sends "100 Continue", then "200 OK" with the body "A"
def response = Unirest.get("https://partner.example.com/api").asString()
response.status   // Before: 200
                  // After:  100
response.body     // Before: "A"
                  // After:  "HTTP/1.1 200 OK ... A"
```

What to do:if your script sets an `Expect` header, remove it, because that header asks the server to send `100 Continue`. If the server sends `100 Continue` without being asked, ask the server administrators to disable that behaviour.

### Old-style cookies

Some older servers set cookies with a `set-cookie2` header instead of `Set-Cookie`. If that header's name is in lowercase and the cookie is for a different port from the one your script called, the cookie will no longer be stored. Cookies sent with `Set-Cookie` aren't affected.

```
// The server answers the first request with
//   set-cookie2: session=abc; Version=1; Path=/; Port="8080"
Unirest.get("https://partner.example.com/login").asString()
Unirest.get("https://partner.example.com/api").asString()
// Before: the second request sends the session cookie
// After:  the second request doesn't send it
```

What to do: read the cookie from the first response and send it yourself.

```
def login = Unirest.get("https://partner.example.com/login").asString()
def cookie = login.headers.getFirst("set-cookie2").split(";")[0]   // "session=abc"
Unirest.get("https://partner.example.com/api").header("Cookie", cookie).asString()
```

### Invalid response headers

If a response contains a header line without a colon, that line will be ignored and no exception will be thrown.

```
// One of the header lines in the response is just "Garbage"
Unirest.get("https://partner.example.com/api").asString()
// Before: UnirestException, caused by "Invalid header: Garbage"
// After:  the script gets the response, without that line
```

What to do: nothing, unless your script uses that exception to spot a bad response. In that case, check the status and the body instead.

### Responses cut off part-way

If the connection closes before the full response arrives, the error message will change. In some cases, the script will now receive an exception instead of a partial response. This can happen with any request, including requests to Jira and Confluence.

```
import io.github.openunirest.http.exceptions.UnirestException
try {
    Unirest.get("https://partner.example.com/api").asString()
} catch (UnirestException e) {
    // The connection closes in the middle of the body
    e.message   // Before: ends with "Truncated chunk (expected size: 5; actual size: 2)"
                // After:  ends with "chunked transfer encoding, state: READING_DATA"
}
// The connection closes while the headers are still arriving
//   Before: the script can get a response with only some of the headers and no body
//   After:  the script gets a UnirestException
```

What to do: catch `UnirestException`, and don't rely on the text of the message.

## Forge events: deletion events for child entities

From October 30th, 2026 deleting a space or work item will no longer send deletion events for some of the items inside it, affecting Script Listeners that rely on those events.

### What's changing

As part of moving ScriptRunner for Jira Cloud from Atlassian Connect to Forge, Script Listeners are receiving events through Atlassian's Forge product events instead of Connect webhooks.

We will switch to Forge product events on October 30th, 2026. Until then, listeners behave as they do today.

With Atlassian Connect, deleting a parent entity also sends a deletion event for some of its child entities. For example, deleting a work item also sends a deletion event for each of its comments, worklogs, and issue links.

With Forge, Atlassian sends only a single deletion event for the parent entity. So in this example, only the work item deletion event is sent and no separate events are sent for its children. Script Listeners that rely on these child deletion events will stop firing in that situation. This is how Atlassian's Forge platform works, so ScriptRunner cannot make any changes. For details, refer to [Atlassian's Forge events documentation](https://developer.atlassian.com/platform/forge/events/#handling-cascading-events-in-jira).

### Potential impacts on Script Listeners

You are affected if both of the following apply:

-   You have Script Listeners that run on deletion events for child entities, such as Worklog Deleted, Comment Deleted, Issue Link Deleted, or Version Deleted.
-   You rely on those listeners firing when the parent space or work item is deleted.

Listeners still fire when you delete a child entity directly.

Tip: When you delete a work item, deletion events are no longer sent for its worklogs, comments, or issue links, and when you delete a space, deletion events are no longer sent for its versions. This change does not affect Issue Deleted events on space deletion or Attachment Deleted events on work item deletion, because those events were never sent by Connect in those cases. Board Deleted and Issue Type Deleted events continue to be sent by Forge.

ScriptRunner for Jira Cloud provides you with [Deprecation Reports](deprecation-notices-overview/deprecation-reports.md) that highlight the usage of Atlassian's deprecated endpoints, fields, and event types in your instance.

## Migration of admin pages to Forge

We have migrated ScriptRunner for Jira Cloud admin pages to Forge!

All of your data will remain unaffected and accessible. Other than the following updates, ScriptRunner for Jira Cloud features function the same, and there is no removal of features. We have a couple of changes in how you access ScriptRunner for Jira Cloud and Enhanced Search:

-   [New admin page navigation](https://docs.adaptavist.com/sr4jc/latest/release-notes/release-notes#concept-3266--en__section-56)
-   [Updated ScriptRunner visibility for non-administrators](https://docs.adaptavist.com/sr4jc/latest/release-notes/release-notes#concept-3266--en__section-147)

Warning:

Action Required: Update your bookmarks

Administration page URLs have changed since migration. Please update your bookmarks for any administration pages you have saved.

To learn more, please visit the [Release Notes](https://docs.adaptavist.com/sr4jc/latest/release-notes/release-notes#concept-3266--en).

## Behaviours planned maintenance

CAUTION:

Update: Behaviours app is now disabled

We have now disabled the Behaviours companion app. All migrations and upgrades are complete, and any of your existing Behaviours have now been moved to the main ScriptRunner for Jira Cloud app.

Date of change: August 18th 2026

## Behaviours will no longer be a companion app from August 3, 2026

The companion app will be disabled as its functionality moves into ScriptRunner.

During this transition, you can expect:

-   existing Behaviours to run as normal.
-   a maintenance screen to display on your instance during a short period of downtime lasting no longer than 30 minutes.
-   Behaviours admin pages to be inaccessible.
-   migrations to occur outside normal working hours, where possible.
-   a message informing you that _multiple UI modification apps are trying to change the same field property._

Your data will be safely and seamlessly migrated, and no data will be lost.

Date of change: from August 3rd 2026

## Deprecation notice: Atlassian response body links format change

Atlassian is changing the format of URLs returned in REST API response bodies. The following links will no longer use your site's base URL (

[https://your-site.atlassian.net/rest/api/...](https://your-site.atlassian.net/rest/api/...)

), and instead use the Atlassian API gateway format ([https://api.atlassian.com/ex/jira/cloud-id/rest/api/...](https://api.atlassian.com/ex/jira/cloud-id/rest/api/...)).

Scripts that read these URLs from a response and use them in subsequent requests within the script environment are not affected.

Scripts may be affected if they:

-   manipulate these URLs directly, or
-   pass these URLs outside the script environment.

If relevant, review any scripts that depend on the current URL format and update accordingly.

For example:

-   Before: [https://your-site.atlassian.net/rest/api/issue/ABC-123](https://your-site.atlassian.net/rest/api/issue/ABC-123)
-   After: [https://api.atlassian.com/ex/jira/\[cloud-id\]/rest/api/issue/ABC-123](https://api.atlassian.com/ex/jira/[cloud-id]/rest/api/issue/ABC-123)

You can find your cloud ID using one of the methods in [this guide](https://support.atlassian.com/jira/kb/retrieve-my-atlassian-sites-cloud-id/).

Date of change: July 14th 2026

## Advance notice: ScriptRunner Enhanced Search for Jira Cloud migration to Native Jira Search

ScriptRunner Enhanced Search for Jira Cloud is moving to native Jira search. As part of this transition:

-   Searches will be integrated into the native Jira search bar.
-   Custom JQL functions will be used.

Check out our [Enhanced Search Migration to Forge](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes/enhanced-search-migration-to-forge) section for more information.

## Deprecation notice

### Atlassian's Transition to Forge Events and Missing Event Properties

Due to [Atlassian's platform changes](https://www.atlassian.com/blog/developer/announcing-connect-end-of-support-timeline-and-next-steps) the transition to native Forge events is required, and the deprecation of the old event model. The new Forge events have a different structure and do not include all properties previously available resulting in missing properties that cannot be retrieved from the Atlassian API.

Check out our [Atlassian's Transition to Forge Events and Missing Event Properties](https://docs.adaptavist.com/sr4jc/latest/release-notes/release-notes#atlassians-transition-to-forge-events-and-missing-event-properties--en) section for more information.

Date of change: 31st January 2026

### Atlassian deprecation of Parent and Epic Link fields

Atlassian have announced that parent and child issue associations are being standardised, resulting in the deprecation of the `Epic Link` and `Parent Link` custom fields in the REST API and webhooks.

Parent Link deprecation

Date of change: June 13th 2025

Epic Link deprecation

Date of change: September 13th 2025

Check out our [Breaking Changes](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes/atlassian-epic-and-parent-fields-jira-rest-api-deprecation) section for more information.

## HAPI method removal notice

Date of change: August 1st 2025

The following [HAPI methods](https://adaptavist-api-docs-prod.s3.amazonaws.com/api/javadoc/cloud/scriptrunner/latest/hapi/jira/groovydoc/com/adaptavist/hapi/cloud/jira/groups/Group.html#add\(java.lang.String\)) are scheduled to be removed on August 1st, 2025 as they are only available in [HAPI for ScriptRunner DC](https://docs.adaptavist.com/sr4js/latest/features#hapi--en).

-   `Groups.getByName("administrators").add(String accountId)`
-   `Groups.getByName("administrators").add(User accountId)`

## Date change for Atlassian REST API search endpoints deprecation

Date of change: August 1st 2025

In March, we announced the [Breaking Change](https://docs.adaptavist.com/sr4jc/latest/release-notes/release-notes#atlassian-rest-api-search-endpoints-deprecation--en) that search endpoints would be deprecated after May 1st 2025. We're pleased to share an update: the deprecation date has now been extended to August 1st 2025.

## Deprecation notice

### Atlassian REST API search endpoints deprecation

Date of change: May 1st 2025

The following Jira Platform REST endpoints will be deprecated and no longer available for use after May 1st 2025:

-   `GET /rest/api/2|3|latest/search`
-   `POST /rest/api/2|3|latest/search`
-   `POST /rest/api/2|3|latest/search/id`
-   `POST /rest/api/2|3|latest/expression/eval`

Check out our [Atlassian REST API Search Endpoints Deprecation](https://docs.adaptavist.com/sr4jc/latest/release-notes/release-notes#atlassian-rest-api-search-endpoints-deprecation--en) section for more information.

## Atlassian's new transition experience compatibility with Jira expressions

Date of change: From April 2025

Atlassian's [new transition experience](https://community.atlassian.com/forums/Jira-articles/Now-GA-try-the-new-issue-transition-experience-in-Jira/ba-p/2734436) in Jira is being permanently rolled out from April 2025. As a consequence, how your Jira expressions ([Restrict transitions](https://docs.adaptavist.com/sr4jc/latest/features/workflow-rules/restrict-transitions) and [Validate details](https://docs.adaptavist.com/sr4jc/latest/features/workflow-rules/validate-details)) work will change.

Check out our [Compatibility of Atlassian's New Transition Experience in Jira Workflows](https://docs.adaptavist.com/sr4jc/latest/release-notes/breaking-changes/compatibility-of-atlassians-new-transition-experience-with-jira-expressions) section for more information.

## Java version upgrade

Date of Change: September 2024

We have upgraded the execution environment where your scripts run from Java 11 to Java 17.

Java 17 is a Long-Term Support (LTS) release, which means it will receive extended support and updates.

### Removed features:

Removal of RMI Activation: The RMI Activation mechanism has been removed in Java 17. If your application relies on this feature, you'll need to find an alternative solution.

Removal of Nashorn JavaScript Engine: The Nashorn JavaScript engine was deprecated in Java 11 and removed in Java 15.

## Groovy version upgrade

Date of change: October 2023

We have updated ScriptRunner for Jira Cloud to Groovy 4!

As outlined below, we have identified breaking changes that could affect your scripts. [Adaptavist ScriptRunner Support](https://www.scriptrunnerhq.com/help/support) is available to help you with these issues.

### Groovy breaking changes

#### Conflicting isser and getter methods

Warning: This change was discovered after the first Groovy 4 communication from ScriptRunner for Jira Cloud, so it may require your attention even if you followed our initial instructions. The fix for this must be implemented by 31 December 2023.

We have created a temporary workaround for this issue. Your scripts will not break until we remove this workaround on 31 December 2023.

If you are using objects of classes that implement conflicting isser and getter methods and you are using the property syntax to get the getter value, your code can break with Groovy 4.

FIX: In Groovy 4, if you are using objects of classes that implement conflicting `isser` and `getter` methods, and using the property syntax to get the getter value, you must re-write the logic to use the getter method directly.

For example, in Groovy 2, the `get` call below returns the value of `JsonArray` object (contents of `array`), and the `JsonNode` class has conflicting `isser` and `getter` methods:

Groovy 2 code

```
def theArray = get("/rest/api/2/issuetype")
        .header('Accept', 'application/json')
        .asJson().body.array
 
theArray // In Groovy 2 this is used to return the value of getArray() method of JsonNode
```

In Groovy 4, `theArray` will be the return value of the method `isArray()` of `JsonNode`. So the above code should be written as:

Groovy 4 code

```
def theArray = get("/rest/api/2/issuetype")
        .header('Accept', 'application/json')
        .asJson().body.getArray()
```

### Node not found and issues related to getter functions in Groovy

Note:

This change was discovered after the first Groovy 4 communication from ScriptRunner for Jira Cloud, so it may require your attention even if you followed our initial instructions. The fix for this must be implemented by 31 December 2023.

The Groovy 2 import statement `import groovy.util.slurpersupport` breaks with Groovy 4.

FIX: To fix your scripts that use that import statement, please replace the package name with `import groovy.xml.slurpersupport` `.`

### Unexpected input for ,

The new Groovy 4 parser does not allow empty objects in an array list. Scripts with code like `"a","b",,"c","d"` breaks with Groovy 4.

FIX: To fix your scripts that have empty arrays or lists, please remove the empty objects by adding quote marks ( `""`), like `"a","b","","c","d"`.

Warning: Groovy 4 warning

These are the changes in Groovy 4 that we have identified that are in use by our customers, but there is a potential for scripts to break from other changes. Please review the [Groovy 4 Release Notes](https://groovy-lang.org/releasenotes/groovy-4.0.html) to understand the full changes.

### Unable to resolve class XmlSlurper

The Groovy 2 import statement `import groovy.util.XmlSlurper` breaks with Groovy 4.

FIX: To fix your scripts that use that import statement, please replace it with `import groovy.xml.XmlSlurper`.

### New URLs for ScriptRunner

Date of change: after 12th April 2021

The URLs used for hosting ScriptRunner for Jira and Confluence Cloud are changing. Customers who use a cloud firewall may encounter problems due to this change.

We advise all customers with a cloud firewall to ensure that access to the following wildcard URL is permitted:

\*. [connect.product.adaptavist.com](http://connect.product.adaptavist.com/)

For more information on this change, or if you are having ongoing issues, please contact [Adaptavist Support](https://the-adaptavist-group-support.atlassian.net/servicedesk/customer/portal/27).

## Java version upgrade

Date of change: 14th October 2020

We have upgraded the execution environment where your scripts run from Java 8 to Java 11.

Java 11 has started removing some modules, therefore libraries relying on such modules may cause errors.

For more details see [Oracle's upgrade guide](https://docs.oracle.com/en/java/javase/11/migrate/index.html#JSMIG-GUID-C25E2B1D-6C24-4403-8540-CFEA875B994A).

In case of any issues, we can switch the environment to run scripts from your Atlassian URL on Java 8 to allow time to make any script modifications, where necessary.

## Groovy version upgrade

Date of change: 17th June 2020

We will be upgrading the version of Groovy that your scripts run on from [2.4.17](http://groovy-lang.org/changelogs/changelog-2.4.17.html) to [2.5.12](http://groovy-lang.org/changelogs/changelog-2.5.12.html).

We do not anticipate any significant changes in behavior to your scripts.

Release notes are available on the [Groovy website](http://groovy-lang.org/changelogs.html) and some specific breaking changes are described in the [version 5 release notes](http://groovy-lang.org/releasenotes/groovy-2.5.html#Groovy2.5releasenotes-Breakingchanges).

## New URL for frontend assets

Date of change: 24th March 2020

To align with [Atlassian Cloud app security requirements](https://developer.atlassian.com/platform/marketplace/security-requirements-more-info/) , the frontend URL for assets (JS, CSS, and images) will be updated imminently. Cloud instances using a cloud firewall may encounter problems due to this change.

We advise all users with a cloud firewall to ensure the following URL is whitelisted:

-   `[assets.sr-cloud.connect.adaptavistlabs.com](http://assets.sr-cloud.connect.adaptavistlabs.com/)`

For more information on this change, or if you are having ongoing issues, please contact [Adaptavist Support](https://the-adaptavist-group-support.atlassian.net/servicedesk/customer/portal/27).
