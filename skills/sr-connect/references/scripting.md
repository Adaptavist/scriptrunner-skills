# Writing scripts for ScriptRunner Connect

Load this before writing or editing anything under `scripts/` in a cloned workspace. The runtime is not Node, the clients are typed and thin, and most agent-written failures come from forgetting one of those two facts.

Read first, in the clone: `node_modules/@sr-connect/runtime-types/index.d.ts` for what the runtime provides, the README of each `@sr-connect/*` and `@managed-api/*` package you use, and `ev-params.ts` for the parameters. If the clone has no `node_modules`, the NPM pages carry the same READMEs.

## Runtime

A custom V8 runtime aimed at WinterTC compatibility. ES2020, ESM only, a fresh isolate per invocation. No DOM, no Node standard library, no `require`. `process.env` is an empty object; configuration comes from `context.environment.vars`.

ES2020 bounds the standard library as well as the syntax. Neither the docs nor `@sr-connect/runtime-types` describe `Intl`, `Array`, `String` or `Promise` methods, so treat anything the language added after ES2020 as absent until a probe shows otherwise: `Array.prototype.at`, `Object.hasOwn`, `structuredClone`, `Promise.any`, `String.prototype.replaceAll`, and options an older API gained later. The known case is `Intl.DateTimeFormat`, which takes `dateStyle` but rejects `timeStyle` with `TypeError: Invalid option : option`, an error naming no option. Explicit parts work: `{ timeZone, day, month, year, hour, minute, timeZoneName }`. When a script formats or parses anything beyond a plain method call, probe it with a throwaway script first and note the result in the feedback file.

Each invocation reports its own limits: `context.timeout` in milliseconds and `context.availableMemory` in MB. Read those rather than hard-coding.

| Limit                     | Value                                                                                                                                             |
| ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Invocation duration       | 15 min async, 25 s for a sync HTTP event, 20 s for a waited trigger through the public API's trigger endpoint, which `script trigger --wait` uses |
| Memory                    | 400 MB by default; paid plans can request an 800 MB variant through support                                                                       |
| Chained triggers          | 200 per chain                                                                                                                                     |
| Attachment held in memory | fails above about 100 MB; stream through stored bodies instead                                                                                    |
| Cold start                | 2 to 3 s; enhanced isolation adds 1 to 2 s and makes them more frequent                                                                           |

### Available

| API                                                                                        | Notes                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `console`                                                                                  | The whole family: `log`, `debug`, `info`, `warn`, `error`, `trace`, `assert`, `count`, `time`, `timeLog`, `timeEnd`, `group`. Output goes to the invocation log. Objects are formatted by the runtime. |
| `performance.now()`                                                                        | Returns seconds, not milliseconds.                                                                                                                                                                     |
| `crypto.getRandomValues()`                                                                 | Yes. `window.crypto` is the same object; `window` has nothing else.                                                                                                                                    |
| `crypto.subtle`                                                                            | `generateKey`, `importKey`, `exportKey`, `sign`, `verify` only. No `digest`, `encrypt`, `decrypt`, `deriveKey`, `deriveBits`, `wrapKey`, `unwrapKey`. Formats `jwk`, `raw`, `pkcs8`, `spki`.           |
| `fetch` and `Request`, `Response`, `Headers`, `Blob`, `FormData`, `URL`, `URLSearchParams` | Partial and non-standard; see Fetch below. No `File` class.                                                                                                                                            |
| `TextEncoder`, `TextDecoder`                                                               | `TextDecoder` ignores `fatal`; bad sequences become U+FFFD.                                                                                                                                            |
| `btoa`, `atob`                                                                             | Latin-1 binary strings.                                                                                                                                                                                |
| `setTimeout`, `clearTimeout`, `setInterval`, `clearInterval`                               | The invocation stays alive until timers fire or are cleared. Clear an interval before returning or the run times out.                                                                                  |
| `ServiceError`                                                                             | Global. Thrown by the runtime and by managed APIs when a service call fails. Fields `errorCode?: number`, `service?: string`.                                                                          |
| `AbortProcess`                                                                             | Global `Error` subclass. Thrown from a script it is an ordinary uncaught error.                                                                                                                        |
| `AbortController`, `AbortSignal`                                                           | Stubs, so libraries that build a controller per request (`@anthropic-ai/sdk`) run. `abort()` sets `aborted` and `reason` and calls listeners. It cancels nothing, since `fetch()` ignores `signal`.    |
| `Context`                                                                                  | Global type of the second entry-point argument.                                                                                                                                                        |

### Missing

| Missing                                                                               | Consequence                                                                                                         |
| ------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `Buffer`, `node:*`, `fs`, `http`, `require`                                           | Packages that touch Node APIs do not run. Use `@sr-connect/convert` for encodings.                                  |
| `crypto.subtle.digest`, `encrypt`, `decrypt`                                          | No plain hash. See Hashing under Fetch. JWT signing works through `sign`; use `jose-browser-runtime`, not `jsonwebtoken`. |
| `fetch` with a `Request` object, `signal`, `redirect`, `credentials`, `mode`, `cache` | Pass a URL string and `method`, `headers`, `body`, `agent` only.                                                    |
| Streaming bodies                                                                      | The whole response is buffered before the promise resolves.                                                         |
| WebSocket, streams, `structuredClone`, `queueMicrotask`, `crypto.randomUUID`          | Not available. `ulid` from the verified list covers IDs.                                                            |
| `Intl.DateTimeFormat` `timeStyle`, and library additions after ES2020 in general      | `TypeError: Invalid option : option`. Pass explicit date parts; `timeZone` with them works in Runtime V2 (one agent, 2026-11-09). Probe before relying on anything newer than ES2020. |
| Unhandled rejection capture                                                           | A rejection on a promise you did not await is lost silently. Await everything or attach `catch`.                    |

### Runtime V2

New workspaces run V2. `TextEncoder`/`TextDecoder` use far less memory, and `fastTransfer` appears on `TextDecoder.decode()` and on `@sr-connect/convert`'s buffer functions. With `fastTransfer` the `ArrayBuffer` is passed by reference and your copy becomes invalid afterwards. Leave it off if you still need the buffer.

### Context

```ts
interface Context<EV = any> {
	readonly startTime: number // UNIX ms
	readonly timeout: number // ms the invocation may run
	readonly availableMemory: number // MB
	readonly invocationId: string
	readonly environment: {
		readonly uid: string
		readonly name: string
		readonly vars: EV
	}
	readonly queuedAt?: number // queued invocations only
	readonly queue?: { readonly uid: string; readonly name: string; readonly groupId: string }
	readonly deployment?: { readonly uid: string; readonly version: string; readonly label?: string } // undefined on HEAD
	readonly rootTriggerType: 'EXTERNAL' | 'MANUAL' | 'SCHEDULED' | 'MANUAL_EVENT_LISTENER'
	readonly triggerType: 'EXTERNAL' | 'MANUAL' | 'SCHEDULED' | 'MANUAL_EVENT_LISTENER' | 'CHAINED'
}
```

`EV` is the global interface `ev-params.ts` declares. `triggerType` is `CHAINED` when another script triggered this one; `rootTriggerType` says how the chain started.

## Script shape

Three language modes exist, js, ts and ts-strict. Always work in ts-strict and write as if strict is on regardless. Managed API return types widened with a generic such as `getIssue<null>(...)` only infer as nullable under strict.

A triggerable script exports an unnamed default async function. The platform passes `context` second:

```ts
export default async function (event: IssueCreatedEvent, context: Context<EV>): Promise<void> {
	// logic
}
```

`event` is the typed event for a listener, the payload for a programmatic trigger, `{}` when none was given, `any` for a manual run. A utility script has no default export and exports named functions; any exported function can also be the target of `triggerScript`.

File layout: imports, the entry function, supporting functions in reading order declared with `function`, types last. Shared logic in `scripts/Utils/<Service>.ts`, shared types in `scripts/Utils/Types.ts`; in an existing workspace, use the folder it already has, `utils/` or `Utils/`, rather than adding a second. Listener handlers are named `On<Event>.ts`; scheduled jobs after the job, `SyncIssues.ts`. Prefer extending an existing script over adding one. Never edit `scripts/api/**` or `ev-params.ts`; both are generated.

## Code style

Write every script for two readers: the person who maintains it, and the visual flow, which charts what the code does without running it. Code that reads plainly charts plainly.

**Documentation is required in every script you write or change, on every line it names, before every push.** The visual flow shows these comments in each step's details and on hover; a script without them charts as bare code.

- Every function, the entry function included, gets a JSDoc. Its first sentence says what the function does: the chart shows that sentence on hover and the whole comment in the details of every call to the function. Detail goes in later sentences. Leave out `@param` and `@returns` unless they say something the types do not.
- Put a JSDoc, `/** ... */`, directly above every statement that becomes a step in the chart: a Managed API call, a managed or global `fetch`, a record storage call, a `triggerScript`, an `if` or `switch`, a loop, an iteration such as `items.filter(...)` or `items.map(...)`, a `try` and a `throw`. Code that only works on data counts too: the chart draws its loops, iterations and early returns as data steps, lighter, which the reader can hide. An iteration's comment goes above the statement that holds it, the `const` or the `return`. A `throw` inside an `if` gets its own comment as well as the one above the `if`: the chart draws both. Above an `if`, a `switch`, a loop or a `try` the comment describes the whole block; a statement with several steps shows it on the first. Above a `case` or `default` it goes to the first step under it, and above a call inside `Promise.all([...])` to that call.
- Every interface and type gets a JSDoc too, saying what it holds. The chart does not show it, but the next person to read the code does.
- A `//` comment is not shown. Above any of those statements, write `/** ... */`, never `//`.
- Write every one of these comments as How to write the comments below says: the action first, in plain words, for a reader who does not read code.
- Comment the why, not the what, everywhere else.
- Before each push, read every script you changed from top to bottom against this list: each function, interface and type has its JSDoc, each step named above has a `/** ... */` directly above it, every `throw` included, and each comment starts with the action. Add or rewrite what falls short, then push. Then generate the visual flow, as Visual flow in `references/cli-workflow.md` describes: its `result.missingComments` lists each step and function still without a comment, with what to add.

### How to write the comments

Many of the people who read these comments in the visual flow are not developers. They open it to see what an integration does and to check it does what they asked for, and they have never been taught to read code. Write each comment so that such a reader can follow the whole logic from the comments alone.

- **Start with the action.** The first words say what happens at this step, with a verb: `Check if`, `Throw an error if`, `Read`, `Save`, `Post`, `Download`, `Iterate over`, `Start`. The details and the reason follow the action, in the same comment. A comment that gives only a detail or a reason, such as `Quiet retries on rate limiting, so a long run does not fill the console.`, leaves the reader guessing what the step does.
- **Explain the logic in plain words.** Say what the step means for the integration, not how the code does it: `Check if the announcement has been posted already`, not `Check if the guid is in postedGuids`. Leave out code terms such as `undefined`, `null`, `array`, `guid`, `state` and `timestamp`. Use the product's own terms where they are the right ones: parameter, Record Storage, Managed API, event listener, scheduled trigger. When a technical term is unavoidable, say in a few words what it means the first time it appears.
- **Name what the step works with.** A parameter by its key, exactly as written, so the reader can find it in the environment: `the SLACK_CHANNEL parameter`. A service by its name, and how the step reaches it: `via Managed API`, `in Record Storage`.
- **Say what each outcome means** when the next step does not show it: `Check if the announcement has no title, link or readable date, and if so, skip it.`
- **Word a check the way the code tests it.** The chart labels the branch where the condition holds `yes`, so `yes` has to be the case the block handles. Above `if (!vars.SLACK_CHANNEL)`, write `Check if the SLACK_CHANNEL parameter is missing`, not `is set`: the chart reads it as "missing? yes, throw an error".
- **Say what an error means for the run.** A `throw` stops the run and marks it as failed, and the reader should know why that is the right thing here: `Throw an error if the feed could not be downloaded, so the run fails rather than looking as if there is no news.`

Start each kind of step like this:

| Step | Starts with | Example |
| --- | --- | --- |
| `if` | `Check if`, the condition as the code tests it, so that yes is the case the block handles, then what happens when it holds | `Check if the LOOKBACK_DAYS parameter is a number greater than 0` |
| `throw` | `Throw an error if` and what went wrong, then why the run should stop | `Throw an error if the SLACK_CHANNEL parameter is not set, since there is no channel to post to` |
| `switch` | `Choose what to do based on` and the value | `Choose what to do based on the kind of change Jira reported` |
| Loop | `Iterate over` the items, and what is done with each | `Iterate over the new announcements and post each one, oldest first, so the channel reads in the order AWS announced them` |
| Iteration: `filter`, `map`, `flatMap`, `find`, `some`, `every`, `reduce` | What it does with each item: `Keep each`, `Turn each`, `Find the first`, `Check if any`, `Check if every`, `Combine` | `Keep each announcement that has not been posted yet` |
| `try` | `Try to` and the action, then what happens if it fails | `Try to update the issue, and whatever happens, mark the sync as finished` |
| Managed API call | The action, then the service and `via Managed API` | `Post the announcement to the Slack channel via Managed API` |
| `fetch` | The action and what it reaches | `Download the AWS What's New feed as XML text` |
| Record storage call | `Read`, `Save` or `Delete`, what, and `in Record Storage` | `Save how far this run got in Record Storage, so the next run carries on from there` |
| `triggerScript` | `Start the` script's name, then why | `Start the SyncIssues script for this project, so each project syncs in a run of its own` |
| Function | What it does, verb first | `Downloads the AWS What's New feed as XML text.` |
| Interface or type | What it holds | `Interface for holding one announcement read from the feed.` |

What the reader sees changes like this:

| Not | Write |
| --- | --- |
| `Fail with the parameter's name rather than posting to nowhere.` | `Check if the SLACK_CHANNEL parameter is missing.` |
| `A feed that did not load must fail the run, not look like "no news".` | `Check if the feed failed to download. A feed that did not load must fail the run, not look like there is no news.` |
| `Oldest first, so the channel reads in the order AWS announced things.` | `Iterate over the new announcements and post each one, oldest first, so the channel reads in the order AWS announced them.` |
| `Link previews are off so each announcement stays one short line in the channel.` | `Post the announcement to the Slack channel via Managed API. Link previews are off, so each announcement stays one short line.` |
| No comment above `throw` | `Throw an error if the feed could not be downloaded.` |

The example below follows every rule in this section. Read the rest of the section too: Shape, Control flow, the table of loops, Avoid, Formatting, and Data and types.

```ts
import JiraCloud from './api/jira/cloud';
import { IssueCreatedEvent } from '@sr-connect/jira-cloud/events';
import { RecordStorage } from '@sr-connect/record-storage';

const NOTIFIED_PREFIX = 'notified-';

/**
 * Tells the team chat about a new urgent issue, once per issue.
 *
 * Runs each time an issue is created in Jira. Issues that are not urgent, and issues the integration created itself,
 * are skipped.
 */
export default async function (event: IssueCreatedEvent, context: Context<EV>): Promise<void> {
	/** Check if the CHAT_WEBHOOK parameter is missing, since without it there is nowhere to post. */
	if (!context.environment.vars.CHAT_WEBHOOK) {
		/** Throw an error if the CHAT_WEBHOOK parameter is not set, so the run fails and the owner is told. */
		throw new Error('Parameter CHAT_WEBHOOK is not set in this environment.');
	}

	/** Check if the issue is not urgent, or the integration created it itself, and if so, stop. */
	if (!isUrgentFromSomeoneElse(event, context)) {
		return;
	}

	const storage = new RecordStorage();

	/** Check if the team was already told about this issue, and stop if so: the same event can arrive twice. */
	if (await wasNotified(storage, event.issue.key)) {
		return;
	}

	const summary = await getSummary(event.issue.key);

	await postToChat(context.environment.vars, event.issue.key, summary);
	await markNotified(storage, event.issue.key);
}

/** Checks if the issue is urgent, and someone other than the integration's own account created it. */
function isUrgentFromSomeoneElse(event: IssueCreatedEvent, context: Context<EV>): boolean {
	const isUrgent = event.issue.fields.priority?.name === 'Highest';
	const isOwnChange = event.user.accountId === context.environment.vars.SERVICE_USER_ID;

	return isUrgent && !isOwnChange;
}

/** Checks if the team has already been told about the issue. */
async function wasNotified(storage: RecordStorage, key: string): Promise<boolean> {
	/** Check if Record Storage holds a record for the issue. There is one for each issue the team was told about. */
	return storage.valueExists(`${NOTIFIED_PREFIX}${key}`);
}

/** Reads the issue's summary from Jira. */
async function getSummary(key: string): Promise<string> {
	/** Read the issue's summary from Jira via Managed API, as it is now rather than as the event carried it. */
	const issue = await JiraCloud.Issue.getIssue({ issueIdOrKey: key, fields: ['summary'] });

	return issue.fields?.summary ?? key;
}

/** Posts one line about the issue to the team chat. */
async function postToChat(vars: EV, key: string, summary: string): Promise<void> {
	/**
	 * Send the message to the team chat, at the address in the CHAT_WEBHOOK parameter. Each environment sets its own
	 * address, so each posts to its own channel.
	 */
	await fetch(`${vars.CHAT_WEBHOOK}/messages`, {
		method: 'POST',
		headers: { 'Content-Type': 'application/json' },
		body: JSON.stringify({ text: `${key} is urgent: ${summary}` }),
	});
}

/** Remembers that the team has been told about the issue. */
async function markNotified(storage: RecordStorage, key: string): Promise<void> {
	/** Save a record for the issue in Record Storage, kept for 30 days so the records do not pile up for ever. */
	await storage.setValue(`${NOTIFIED_PREFIX}${key}`, true, { ttl: 30 * 24 * 60 * 60 });
}
```

Shape:

- The entry function reads like a table of contents: the checks that end the run early first, then one call per step to a function whose name says what the step does.
- One job per function, named with a verb for what it does in the integration's terms, `findOpenIssues` or `postSummaryToChannel`, never `process` or `handle`. The chart labels a call with the call as written and opens each function as a flow of its own.
- Keep data shaping, such as mapping, filtering and formatting, in pure functions, apart from the functions that call a service, use record storage or trigger a script. The chart draws a pure function with a loop, an iteration or an early return as a data step, lighter than the steps that reach a service, and leaves out one with none, such as a formatting helper. So the reader sees which steps touch other systems and can follow the rest, and the pure functions can be tested on their own.
- Keep it simple. Plain functions called by name; no classes, generic dispatchers, wrappers that take a callback, or recursion for the workflow itself. When two ways work, write the obvious one.

Control flow:

- `if` or `switch` for anything that does something. A ternary, `&&` or `||` only to choose a value; one that calls a service still draws a decision, labelled with the bare expression.
- Give a condition with more than one part a name, through a function or a `const`: `if (isUrgentFromSomeoneElse(event, context))`. The chart's decision shows the condition as written.
- Return early for the cases the run skips, and nest at most two levels deep; a deeper block becomes a function.
- `async` and `await`, never `.then()` chains.
- Await or return every call to a service, `fetch`, record storage, `triggerScript` and your own async functions. Nothing waits for one you don't: the run can end before it does, and its error is not caught. Write `void` before a call only when the user asked for one nothing waits for. No `setTimeout` or `setInterval` to do work later; await the work, after an awaited delay if it has to wait. The visual flow warns with `NOT_AWAITED`.

Lists, loops and repetition, readable first and then short:

| To | Write | Not |
| --- | --- | --- |
| Do work for each item, one at a time | `for (const item of items)`, with `break`, `continue` and `return` as needed | `items.forEach(...)`, which cannot wait, stop or return |
| Use the index too | `for (const [index, item] of items.entries())` | `for (let i = 0; ...)`, unless you step by more than one |
| Go over an object's keys | `for (const [key, value] of Object.entries(record))` | `for...in`, which also yields inherited keys |
| Transform, pick or test a list | `map`, `filter`, `find`, `some`, `every` and `flatMap` with a short, pure callback | a loop that pushes into an array |
| Fold a list into one value | `reduce` for a sum or a count; `Object.fromEntries(items.map(...))` for a lookup by key | a `reduce` whose callback runs past two lines |
| Call for many items at once | `await Promise.all(items.map((item) => call(item)))` for a few; `throttleAll`, as Calls below describes, with its cap in a parameter when there are many or the API limits the rate | hand-made batches |
| Call two unrelated things | one after the other, unless the user asked for speed | `Promise.all([a(), b()])` only to save a moment |
| Read every page | one function, such as `findAllIssues(jql)`, with a `do...while` on the vendor's cursor that returns the items | paging code repeated at each call; an async generator, unless the pages do not fit in memory |
| Choose what to do by event type | `switch (event.webhookEvent)` with one call per case and `default: throw` | a map of handler functions; an `if` chain on the same value |
| Handle a call that may 404 | an `errorStrategy` that answers `null`, then an `if` on it | a `try`/`catch` around the call that swallows it |
| Release what you took | `try { ... } finally { release }` | releasing in both the `try` and the `catch` |
| Avoid repeating yourself | one function for steps that differ only in values, with the values as arguments; a `const` for a literal used twice; shared helpers in `Utils/` | one function that does different things depending on a flag argument |

Avoid, even where the chart draws it:

- An `async` callback, or one that returns a call, given to `forEach`, `filter`, `find`, `findIndex`, `some` or `every`, and a `map(async ...)` whose promises nothing awaits. Nothing waits for the calls, their errors are not caught, and a promise always passes a test. Use `for...of` with `await`, or `await Promise.all(items.map(...))`. The visual flow warns with `NOT_AWAITED`.
- A `reduce` over promises to run calls in order. Write `for...of` with `await`.
- Labelled `break` and `continue`, and labelled blocks left with `break`. Move the inner loop or the block into a function that returns what the code after it needs.
- Keeping a Managed API client or its methods anywhere but its import: destructured or aliased, `const { Issue } = JiraCloud` or `const getIssue = JiraCloud.Issue.getIssue`, or kept in a class, an object, a `let` or an array, or returned from a function. Write the call in full where it is made, so each call says which API it reaches; when a function needs the client, pass it as an argument typed `typeof JiraCloud`. The visual flow warns with `CLIENT_NOT_FOLLOWED` where it can't follow one.
- Calling a method whose version depends on the object's class, one a subclass overrides, an abstract one or one an interface declares, and calling a function picked from an array of functions, from an object's values or a `let` given more than one, or a Managed API client chosen with `?:` or given to a `let`. The chart draws every version or connection it can find under one step chosen at run time, not the one that runs, and marks a call it can find no function for as not known. Call the function the step needs by name. The visual flow warns with `DYNAMIC_CALL`.
- Your own wrappers that take a callback, such as `withRetry(() => ...)`. A Managed API's `errorStrategy` retries its calls; otherwise write a named function with a loop.
- Functions that build and return other functions, such as a factory that returns a poster for one base URL. Pass the values as arguments instead; the chart cannot work out the URLs such a function builds.
- Nested ternaries. Use an `if` or a `switch`.
- A chain of more than three array calls, or one whose callbacks run past one line. Name the results of the steps.
- A boolean argument that switches what a function does. Write two functions whose names say which.
- Changing an object or array a caller passed in. Return the new value.

Formatting:

- Braces around every block, even one with a single statement, and the body on its own line after the opening brace. Never `if (done) return` or `if (done) { return }` on one line. The clone's Prettier moves a braced body onto its own lines but does not add missing braces.
- A blank line between blocks of logic, such as the early returns, the reads, the decision and the writes. One statement per line; give a result you pass on its own `const` rather than nesting calls inside calls, but no temporary variable only to return it.
- Run the clone's `lint:fix` script rather than fixing style by hand. An unused `context` warning is fine. In a workspace written in the web application, run it on the files you changed only; over the whole tree it reformats every script, as `references/cli-workflow.md` says under Building.

Data and types:

- Nothing at the top level of a script but imports, functions, types and literal constants that never change, such as a record key prefix or a fixed vendor host. No objects, arrays, maps, instances, caches or counters there. Anything configurable is a parameter; state that outlives the invocation goes in record storage.
- Pass data between functions as arguments. A record storage instance set up with options, a Managed API client, `context` and `context.environment.vars` may be passed as well. Give such a parameter its type, `storage: RecordStorage`, `client: typeof JiraCloud` or `vars: EV`, so the chart can follow it.
- Build a URL in the function that sends it, from literal text, parameters, `const`s and helpers that only return a template literal. A URL kept in a `let` changed in a loop shows in the chart as a URL built at run time.
- Call a Managed API method by name, `JiraCloud.Issue.getIssue(...)`, never `JiraCloud.Issue[name](...)`, and give `triggerScript` its target script as a literal.
- Write a record storage key as a literal prefix and the variable part, `` `order-${order.id}` ``, so the chart shows which records scripts share.
- No `any`, `unknown`, `as` or `!` unless the type cannot be written or found in `node_modules`; then a comment says why. Inference is fine when the right-hand side is clear. Annotate a return type rather than casting at `return`.
- `??` over `||`. Options objects inline so the editor can complete them.

Errors and dependencies:

- Do not catch an error only to log it; uncaught errors are logged with a stack trace, mark the run as failed and notify the workspace owner, which is what you want for anything the logic does not account for. Handle the expected cases and let the rest bubble.
- No third-party integration SDKs for a service that has a connector. Use the connector, the Generic connector, or `fetch`.
- No tests unless asked; see `testing.md`.

## Parameters

Configured per environment, read as `context.environment.vars`. The clone's `ev-params.ts` declares the global `EV` interface from the workspace's parameters and is regenerated after every parameter change.

```ts
export default async function (event: any, context: Context<EV>) {
	const baseUrl = context.environment.vars.BASE_URL
	const timeout: number = context.environment.vars.Http.TIMEOUT_MS // FOLDER gives one level of nesting
}
```

Name every parameter in SCREAMING_SNAKE_CASE, `BASE_URL`, `JIRA_PROJECT_KEY`, and every folder in PascalCase: the folder `Http` with `TIMEOUT_MS` inside. A key takes letters, digits and underscores only, up to 50 characters, and is unique among its siblings. In a workspace whose parameters already follow another style, match it rather than rename them: a renamed key breaks every script that reads the old one.

| Parameter type                                | TypeScript                                                        |
| --------------------------------------------- | ----------------------------------------------------------------- |
| TEXT, PASSWORD, MULTILINE_TEXT, SINGLE_CHOICE | `string` (choice options become a string union in `ev-params.ts`) |
| NUMBER                                        | `number`                                                          |
| BOOLEAN                                       | `boolean`                                                         |
| DATE                                          | ISO 8601 `string`                                                 |
| MULTIPLE_CHOICES, LIST                        | `Array<string>`                                                   |
| MAP                                           | `Record<string, string>`                                          |

Text-like values cap at 4000 characters. Every parameter is declared optional in `ev-params.ts`, `GREETING?: string`, whether or not it is marked required; the one exception is BOOLEAN, which arrives as `false` rather than absent. A required one carries `Required: yes` in its JSDoc, which is where to read which parameters the workspace expects a value for. Requiredness is enforced when a value is saved in the web app, not by the environment, so a required parameter can genuinely be `undefined` at runtime: a copied workspace, a new environment or one set up through the API starts with no value until someone sets it, unless the parameter carries a default value.

So check before use, and fail with a message naming the parameter rather than letting `undefined` travel:

```ts
const baseUrl = context.environment.vars.BASE_URL
if (!baseUrl) throw new Error('Parameter BASE_URL is not set in this environment.')
```

A PASSWORD is never readable in code. The script sees `ENV_VARIABLE_<id>`; the real value is injected into an outbound call's URL and headers whatever the call carries, a body-less `GET` included. The body is the one place that depends on the content type: it gets the value when the type is one of `application/json`, `application/xml`, `application/x-www-form-urlencoded`, `text/plain`, `text/css`, `text/csv`, `text/html`, `text/javascript` or `text/xml`, and under any other type the placeholder is sent as it stands. So a PASSWORD cannot be hashed, base64-encoded, concatenated into a Basic credential or passed to `agent`. Store the finished value instead, the complete `Basic ...` string for example, or use TEXT when the code must compute on it.

Every configurable value is a parameter: base URLs, timeouts, retry counts, feature flags, project keys. Never a secret in code. Check `ev-params.ts` before hard-coding; if a parameter does not exist, write against `context.environment.vars.NAME` and create it with `environment-parameter create`.

## API connections and Managed APIs

An API connection is the workspace-level proxy a script imports; a connector supplies its credentials per environment; a Managed API is the typed client generated for it. Managed APIs are thin: request and response shapes are one to one with the vendor API, nothing unified, nothing post-processed. What they add is types, discoverability and error handling with a pluggable strategy.

### Product gotchas

What a vendor's API, its Managed API package and its event types do that the typings and the vendor's docs do not warn about lives in one file per product under `references/product-gotchas/`. Load the file for a product only when a script calls that product's API or handles its events, and only that file; never at skill load and never while probing the platform. Each file has the same sections, The vendor API, The Managed API, Event types and Verify before trusting, and a snapshot date. The file name is the `app list` name lower-cased, spaces and dots to hyphens, the same rule as the setup folders. Connector and listener files keep what a person does in a dialog; a product file holds what the script meets at run time.

| Product              | File                      | Load it when                                                |
| -------------------- | ------------------------- | ----------------------------------------------------------- |
| Atlassian Automation | `atlassian-automation.md` | an Automation rule sends web requests to a Generic listener |
| Confluence Cloud     | `confluence-cloud.md`     | a script calls Confluence Cloud                             |
| Google Sheets        | `google-sheets.md`        | a script calls Google Sheets, or copies a spreadsheet       |
| Atlassian Marketplace | `atlassian-marketplace.md` | a script calls the Marketplace reporting API               |
| Bitbucket Cloud      | `bitbucket-cloud.md`      | a script calls Bitbucket Cloud, its Pipelines above all     |
| HubSpot              | `hubspot.md`              | a script calls HubSpot's CRM through a Generic connector    |
| Jira Cloud           | `jira-cloud.md`           | a script calls Jira Cloud or handles its events             |
| Jira Service Management Cloud | `jira-service-management-cloud.md` | a script calls Jira Service Management Cloud |
| Jira Service Management Cloud Assets | `jira-service-management-cloud-assets.md` | a script calls Assets, its external import above all |
| monday.com           | `monday-com.md`           | a script calls monday.com or handles its events             |
| ServiceNow           | `servicenow.md`           | a script calls ServiceNow or handles its events             |
| Slack                | `slack.md`                | a script calls Slack or handles its events                  |

Atlassian Automation, Atlassian Marketplace and HubSpot are the rows that are not `app list` apps: the first is the sender behind the Confluence Cloud bridge, the other two vendor APIs reached through a Generic connector. A product with no row has no known gotchas yet. When the work finds one, it goes in the feedback notes against the product's name; see Feedback in `references/cli-workflow.md`.

### Three tiers

Use the highest that can do the job.

Managed API method:

```ts
import JiraCloud from './api/jira/cloud'

const issue = await JiraCloud.Issue.getIssue({ issueIdOrKey: 'ISSUE-1' })
console.log(issue.fields?.reporter?.displayName) // response fields are optional in the type
```

Managed fetch on the connection, base URL and auth supplied, you check status and parse:

```ts
const response = await JiraCloud.fetch(`/rest/api/3/issue/${issueKey}`)
if (!response.ok) {
	throw Error(`Unexpected response: ${response.status}`)
}
const issue = await response.json()
```

Global `fetch`, full URL, your own headers. Only when no connector exists, and even then prefer a Generic connector so the credential stays out of code. Every host it reaches needs its own Fetch API destination on the team's Egress Firewall, which a connector's entry does not cover; see Egress Firewall in `cli-workflow.md`.

Before dropping a tier, look harder: read `node_modules/@managed-api/<service>-core/` and its README, try sibling groups such as `Issue`, `IssueAttachment` and `IssueComment`, the verb variants `get`, `create`, `update`, `delete`, `list`, `search`, and the `All` group that holds every method. The fastest route from a vendor endpoint to its method is the core package's `index.js`, which spells every path: `grep -n "/rest/api/3/users" node_modules/@managed-api/jira-cloud-v3-core/index.js` lands on the method that calls it, whose name need not resemble the path. Check its `@deprecated` tag in `index.d.ts` before using it.

### Imports and packages

```ts
import JiraCloud from './api/jira/cloud'
```

Relative path to the generated module under `scripts/api/`, PascalCase name, no `/index` suffix. Runtime package `@managed-api/<service>[-v<N>]-sr-connect`, types and core `@managed-api/<service>[-v<N>]-core`, shared errors and helpers `@managed-api/commons-core`. Examples: `@managed-api/jira-cloud-v3-sr-connect`, `@managed-api/slack-sr-connect`, `@managed-api/generic-sr-connect`.

Never guess a parameter shape. Request interfaces such as `EditIssueRequest` are in `node_modules/@managed-api/<service>-core/types/<group>.d.ts`.

### Calls

`Service.Group.method(options)`. Path and query parameters at the root of the options object, body under `body`. When vendor docs say "parameters" without saying which, check `body`. Do not add headers the client already sets, auth and content type included.

```ts
await JiraCloud.Issue.updateIssue({
	issueIdOrKey: 'ISSUE-1',
	body: { fields: { summary: 'New summary' } },
})
```

Pagination: walk every page with the vendor's own paging fields, `startAt`, `maxResults`, `next` or a cursor, unless told otherwise, and warn the user when that means many calls.

Limited concurrency: when the user asks for calls to run at most a few at a time, use `throttleAll` from `promise-throttle-all` instead of hand-written batches, after adding the package with `package add`. Each task is a function that returns the promise, so a call starts only when a slot is free; plain `Promise.all` starts them all at once. Read the limit from a parameter when the user may want to tune it.

```ts
import { throttleAll } from 'promise-throttle-all'

const results = await throttleAll(
	context.environment.vars.CONCURRENCY,
	issueKeys.map((key) => () => JiraCloud.Issue.getIssue({ issueIdOrKey: key })),
)
```

### Errors

All from `@managed-api/commons-core`: `UnexpectedError` for a JSON parse failure and the like, and `HttpError` with `.response`, parent of `BadRequestError` 400, `UnauthorizedError` 401, `ForbiddenError` 403, `NotFoundError` 404, `TooManyRequestsError` 429, `ServerError` 5xx. Services may add their own, and the app's file under `references/product-gotchas/` names it where one exists.

```ts
import { HttpError, UnexpectedError } from '@managed-api/commons-core'

try {
	const issue = await JiraCloud.Issue.getIssue({ issueIdOrKey: 'ISSUE-1' })
} catch (e) {
	if (e instanceof HttpError) {
		console.error('Jira answered', e.response.status)
	} else if (e instanceof UnexpectedError) {
		throw e
	} else {
		throw e
	}
}
```

`errorStrategy` in the options handles an error before it is thrown; a handler's return value becomes the method's return value. Handlers from most to least specific: `handleHttp400Error`, `401`, `403`, `404`, `429`, `handleHttp5xxError`, `handleHttpAnyError`, `handleUnexpectedError`, `handleAnyError`. The names are the members of `BaseErrorStrategyHandlers` in `node_modules/@managed-api/commons-core/index.d.ts`; read them there before writing one, since a misspelt member is a TS2353 listing the whole union. A handler must return a value; `null` is fine, `undefined` is not. Two special returns: `retry(delayMs?)` and `continuePropagation(skipStrategy?)`. Widen the return type so the fallback is typed:

```ts
import { continuePropagation, getRetryErrorHandler, retry } from '@managed-api/commons-core'

const issue = await JiraCloud.Issue.getIssue<null>({
	issueIdOrKey: 'ISSUE-1',
	errorStrategy: {
		handleHttp404Error: () => null,
		handleHttp429Error: (error, attempt) =>
			attempt < 3 ? retry(1000 + (attempt - 1) * 2000) : continuePropagation(),
	},
})

// the same retry as a helper: total attempts, first delay, increase per attempt
errorStrategy: {
	handleHttp429Error: getRetryErrorHandler(3, 1000, 2000)
}
```

Builder form: `errorStrategy: b => b.http404Error(() => null).retryOnRateLimiting(20)`, or `new ErrorStrategyBuilder()` from `@managed-api/<service>-core/builders/errorStrategy`. `Service.setGlobalErrorStrategy({...})` applies to every call through that import; the default global strategy already retries 429s and setting your own replaces it, so re-add retry if you still want it. Do not use a strategy to throw custom errors; handle the expected cases, a 404 fallback or a 429 retry, and let the rest bubble.

### GraphQL services

monday.com's Managed API is GraphQL-shaped: options carry `args` and `fields`, and the response type follows the selection. The shape and an example are in `references/product-gotchas/monday-com.md`.

### A Managed API on a Generic connector

When the connector for an app is Generic, because of custom credentials or an unusual host, add the app's `@managed-api/*-sr-connect` package through the package manager and construct the client from the connection's ID:

```ts
import { JiraCloudApi } from '@managed-api/jira-cloud-v3-sr-connect'
import Generic from './api/generic'

const JiraCloud = new JiraCloudApi(Generic.connectionId)
const issue = await JiraCloud.Issue.getIssue({ issueIdOrKey: 'ISSUE-1' })
```

The Generic connector's base URL is what the package's paths are appended to, so it stops where those paths start. Slack's package sends `/api/chat.postMessage`, so its base URL is `https://slack.com`, not `https://slack.com/api`. Read the paths in `node_modules/@managed-api/<service>-core/index.js` before choosing it.

## OAuth without a bespoke connector

The Generic connector holds fixed credentials only. For an app that needs OAuth 2.0 with rotating tokens, build the flow in the workspace:

1. Parameters: client ID as TEXT, client secret as PASSWORD if it is only ever placed verbatim into the token request; as TEXT with `--masked` if the app wants it base64-encoded or otherwise computed. Redirect URI and scopes as TEXT.
2. Callback: a Generic event listener, sync, whose `webhookUrl` both starts consent and receives the authorization code. A request without `code` starts it: generate a one-time `state` with `crypto.getRandomValues`, store it in record storage with a `ttl` of a few minutes, and answer `302` with `Location` set to the app's authorization URL carrying that `state`. A request with `code` is the app sending the user back: reject it with `400` when its `state` or the stored one is missing or the two differ, and delete the stored value before going further so it works once. Only then exchange the code for tokens, store them, and return a small HTML page saying so. Without the `state` check, anyone can send the user to the callback with a code for an account of their own, and the workspace stores that account's token. Give the user the `webhookUrl` to open once.
3. Tokens: record storage with `secure: true`, `workspace` scope. Store access token, refresh token and expiry.
4. Refresh on demand: before each call read the token, refresh when it is expired or the call answered 401, store the new pair, retry once. On-demand beats a scheduled refresh; a schedule fails silently between runs.
5. Calls: `fetch` with the bearer header from storage, or a Generic connector with no auth and the header added per call.
6. Several workspaces sharing one token: `team` scope with a `teamScope` partition, and the refresh must then live in one place, usually a scheduled trigger in a dedicated workspace, because consumers cannot coordinate refreshes.

## Event listeners in code

Events for an app live in `@sr-connect/<app>/events`, named `<Action>Event`. The library arrives when a listener for the app is created; look under `node_modules/@sr-connect/<app>/events/` for the types. Working from a clone, run `event-listener create` and `api-connection create` inside its directory: they add the new packages to `package.json`, and a script made from `--script-name` lands in `scripts/`, so install again and carry on. Re-clone, `local-workspace clone --force`, only when the create ran outside the clone. A re-clone overwrites every script the clone recorded with the workspace's copy; a script you edited locally since the last clone or push is moved to `removed-scripts/<stamp>/` first and the run lists it, so push your edits before re-cloning, or copy them back from there.

```ts
import { IssueCreatedEvent } from '@sr-connect/jira-cloud/events'

export default async function (event: IssueCreatedEvent, context: Context<EV>) {
	console.log('Issue created', event.issue.key)
}
```

Some apps expose only a generic event and the app decides the fields; say so to the user.

### Check the input first

A listener script opens by narrowing the event to what the integration is for and returning early otherwise, with one log line saying why. The field is whatever scopes the work: the project key, the repository, the board, the table, the channel. Two reasons. The app may deliver more than the event you registered for: GitHub sends `ping` to every new webhook and a GitHub App webhook adds its own events, a Marketplace webhook sends every Marketplace event, Zendesk's trigger method sends whatever the trigger matched, a Jira webhook without a JQL filter fires for every project. And a vendor-side filter, where the app offers one, is configuration a person can loosen later without touching the code. Ask for the vendor filter too, because it cuts invocations and logs; the check in the script is what keeps the integration correct. Read the scoping value from a parameter, never a literal.

```ts
import { IssueCreatedEvent } from '@sr-connect/jira-cloud/events'

export default async function (event: IssueCreatedEvent, context: Context<EV>) {
	const projectKey = context.environment.vars.PROJECT_KEY
	// Unset is a configuration fault, not an event to ignore: without this the comparison
	// below is false for every event and the integration silently does nothing.
	if (!projectKey) throw new Error('Parameter PROJECT_KEY is not set in this environment.')

	// Every field of the event is optional in the type, so ts-strict needs the `?.`.
	if (event.issue.fields.project?.key !== projectKey) {
		console.log('Ignoring issue', event.issue.key, 'outside project', projectKey)
		return
	}
	// the work
}
```

An app listener's event is the request body and nothing else: no headers, no sender address. So a vendor's webhook secret or signature cannot be checked in the script, and no check goes in. For Microsoft Teams, Zoom, and Slack through its connector, the platform verifies the signature before the script runs. Jira Cloud and Jira Service Management Cloud get a partial check: the platform rejects a `sha256=` signature that does not match, but a request with no `X-Hub-Signature` header, or one without the `sha256=` prefix, reaches the script, so the webhook URL's secrecy still matters there. For the other apps the mechanism goes unchecked. Only a Generic listener hands the script `headers` and `sourceIp`, which is what the recipe below checks with `x-shared-secret`. A vendor's signature over a JSON body cannot be verified there either; see Generic HTTP events. Do not move an integration to a Generic listener for security on your own; `references/cli-workflow.md` says under Hardening when to offer it.

### Two-way syncs and the service user

An integration that listens to an app and also writes to it hears its own writes. Left alone the two sides answer each other forever, and nothing in the platform stops it: the loop ends at the team's monthly execution limit, capped at 500,000 on a plan that reports unlimited, by which time both systems hold the damage and the logs are 500,000 rows deep. Treat loop prevention as part of the design of every cyclic integration, not as hardening added later.

The check that holds is the actor. Every write the integration makes is authenticated as the account that authorized the connector, the service user, so a script ignores any event that account caused and acts only on events caused by somebody else. Read the actor from the event, `event.user.accountId` and its equivalents, and return early with one log line when it matches. The check assumes nobody else works as the service user. When people also act in the app as the connector's account, a shared admin login or a demo run from it, the actor check drops their changes as well. Ask the user whether anyone does, and when someone does, use the marker or the value comparison described below instead of the actor check, not beside it: an actor check that still returns early drops that person's changes before the marker is read.

Resolve the service user's identity at runtime rather than storing it in a parameter, because re-authorizing a connector can change it and a stale value re-opens the loop silently. Call the app's own current-user endpoint through the same API connection the writes go through, Jira Cloud's `/rest/api/3/myself`, GitHub's `/user`, Slack's `auth.test`, and cache the answer in record storage with a TTL so it costs one call an hour rather than one an event.

```ts
const SERVICE_USER_KEY = 'service-user-id'

async function serviceUserId(): Promise<string> {
	const cached = await getRecordValue<string>(SERVICE_USER_KEY)
	if (cached) return cached
	// The Managed API's own current-user method where it has one; managed fetch otherwise.
	const response = await JiraCloud.fetch('/rest/api/3/myself')
	if (!response.ok) throw Error(`Cannot read the service user: ${response.status}`)
	const me = (await response.json()) as { accountId: string }
	// A re-authorized connector can be a different account, so this is cached, never configured.
	await setRecordValue(SERVICE_USER_KEY, me.accountId, { ttl: 3600 })
	return me.accountId
}
```

When the app exposes no such endpoint, probe the connector while building and confirm what you found with the user. When neither is possible, ask, and say plainly what a wrong answer costs: the integration filters nothing, every write is heard back, and the run stops only at the monthly limit. A user who does not know which account authorized the connector is not guessing on your behalf; `connector get` reports the host it points at and the web application's connector page names the account.

Where the event carries no actor at all, or people share the service user's account, the fallback is a marker the other side can recognize, a field the integration owns, a record in storage keyed by the object it just wrote and compared on the way back in, or a comparison that makes a write a no-op when the value already matches. State which one you used in the workspace README, under Considerations.

### Generic HTTP events

`@sr-connect/generic-app/events/http`. Async handlers return `Promise<void>` and the caller gets a default response at once, carrying the invocation ID. Sync handlers return `Promise<HttpEventResponse>` within 25 seconds; 408 past that, 299 on abort, 422 on a malformed response. Prefer async unless the caller needs the answer. The URL path is globally unique; use a random one and add your own check, a shared secret header or an IP allowlist on `sourceIp`, because the endpoint is otherwise anonymous.

```ts
import {
	HttpEventRequest,
	HttpEventResponse,
	buildJSONResponse,
	isBase64,
	isJSON,
	isText,
} from '@sr-connect/generic-app/events/http'
import { convertBase64ToText } from '@sr-connect/convert'

export default async function (event: HttpEventRequest, context: Context<EV>): Promise<HttpEventResponse> {
	// A TEXT parameter created with --masked; a PASSWORD would reach the script as a placeholder
	const secret = context.environment.vars.WEBHOOK_SECRET
	if (!secret) throw new Error('Parameter WEBHOOK_SECRET is not set in this environment.')
	if (!safeEqual(header(event, 'x-shared-secret') ?? '', secret)) {
		return { ...buildJSONResponse({ error: 'unauthorized' }), status: 401 }
	}
	if (isJSON<Payload>(event)) {
		// event.body is Payload
	} else if (isText(event)) {
		// event.body is string
	} else if (isBase64(event)) {
		const text = convertBase64ToText(event.body)
	}
	return buildJSONResponse({ ok: true })
}

// Header names arrive in the caller's casing, so look them up case-insensitively.
function header(event: HttpEventRequest, name: string): string | undefined {
	const wanted = name.toLowerCase()
	const key = Object.keys(event.headers).find((k) => k.toLowerCase() === wanted)
	return key === undefined ? undefined : event.headers[key]
}

// Compares in time that does not depend on where the strings first differ
function safeEqual(a: string, b: string): boolean {
	if (a.length !== b.length) return false
	let diff = 0
	for (let i = 0; i < a.length; i++) diff |= a.charCodeAt(i) ^ b.charCodeAt(i)
	return diff === 0
}
```

The check runs before any work, and it fails closed: an unset parameter throws, which fails the run and tells the workspace owner, and a wrong or missing header answers 401.

Header names keep the casing the caller sent: `X-Shared-Secret` from one client, `x-shared-secret` from another, and HTTP/2 clients send lower case. `event.headers` is a plain object, not a `Headers` instance, so `event.headers['x-shared-secret']` misses a caller that capitalizes, and a secret check written that way fails closed for it. Use a lookup like `header()` above for every header the script reads.

A link that a notification posts, a Slack message or an email pointing at a sync listener's page, must not carry the shared secret: everyone who sees the message holds it from then on. Put a short-lived signed token in the link instead, and check it before the page renders. The runtime has HMAC through `crypto.subtle`:

```ts
// Link: `${url}?resource=${encodeURIComponent(id)}&expires=${expiresAt}&sig=${await sign(secret, `${id}.${expiresAt}`)}`
const MAX_LINK_AGE_MS = 24 * 60 * 60 * 1000

async function sign(secret: string, data: string): Promise<string> {
	const key = await crypto.subtle.importKey('raw', new TextEncoder().encode(secret), { name: 'HMAC', hash: 'SHA-256' }, false, ['sign'])
	const mac = await crypto.subtle.sign('HMAC', key, new TextEncoder().encode(data))
	return Array.from(new Uint8Array(mac), (b) => b.toString(16).padStart(2, '0')).join('')
}

async function linkIsValid(secret: string, params: Record<string, string>): Promise<boolean> {
	const { resource, expires, sig } = params
	// Digits only: a NaN expiry never lapses, and a dot would let the holder move the split in `${resource}.${expires}`
	if (!resource || !expires || !sig || !/^\d+$/.test(expires)) return false
	const expiresAt = Number(expires)
	const now = Date.now()
	if (expiresAt <= now || expiresAt > now + MAX_LINK_AGE_MS) return false
	return safeEqual(sig, await sign(secret, `${resource}.${expires}`))
}
```

Read the parameters from `event.queryStringParams`, and keep the expiry short, minutes to a day, since anyone holding the link can use it until then. `linkIsValid` refuses anything further out than `MAX_LINK_AGE_MS`.

Request shape: `method`, `path`, `queryString`, `queryStringParams`, `headers`, `bodyType?: 'base64' | 'text' | 'json'`, `body?`, `sourceIp`. JSON content types parse to an object, text types to a string, everything else to base64. A parsed JSON body cannot be turned back into the bytes the sender signed, and `JSON.stringify` does not rebuild them, so a sender's signature is verifiable only on a body that arrives as a string, `bodyType` `'text'` or `'base64'`; log one request to see which. For a JSON sender, check a shared-secret header or `sourceIp` instead. Response shape: `status`, `headers?`, `body?`, `isBase64?`. Helpers: `isJSON<T>`, `isText`, `isBase64`, `buildJSONResponse`, `buildPlainTextResponse`, `buildHTMLResponse`. Each builder takes one argument, the body, and returns status 200 with the matching `Content-Type` header; none takes a status. For any other status, spread the builder's result and override `status`, as the 401 above does, or write the response object by hand. Do not modify an existing generic-listener script unless the intent is clear; you cannot see what calls it.

## Scheduled triggers in code

An ordinary entry point with `event: any` and `context.triggerType === 'SCHEDULED'`. UTC, 15-minute floor, not minute-accurate. Six-field CRON, seconds first: `0 0 2 * * *` is daily at 02:00 UTC. Keep the run idempotent and store progress in record storage so a missed or doubled run does no harm.

## Record storage

Key-value storage with JSON serialization. A plain write is last-writer-wins: two invocations writing one key overwrite each other. The one atomic operation is create-if-absent, a write with `denyUpdateOverwrite: true`: when several invocations race to create one key, exactly one succeeds and the rest throw. That is enough for an idempotency guard, a lease or an append log keyed by sequence.

```ts
import { createRecordStorage, getRecordValue, setRecordValue } from '@sr-connect/record-storage'

// standalone, environment scope
await setRecordValue('last-sync', { at: Date.now(), count: 42 })
const lastSync = await getRecordValue<{ at: number; count: number }>('last-sync')

// instance with shared options
const secrets = createRecordStorage({ scope: 'workspace', secure: true })
await secrets.setValue('oauth-tokens', tokens)
```

`new RecordStorage(options)` is exported too and builds the same instance as `createRecordStorage(options)`. Existing
workspace code often uses the class; leave it alone rather than rewriting it to the factory.

| Function                               | Instance      | Does                                            |
| -------------------------------------- | ------------- | ----------------------------------------------- |
| `getRecordValue(key, options?)`        | `getValue<T>` | value, or `undefined` when absent               |
| `setRecordValue(key, value, options?)` | `setValue`    | write, overwriting unless `denyUpdateOverwrite` |
| `recordValueExists(key, options?)`     | `valueExists` | existence without the body                      |
| `deleteRecordValue(key, options?)`     | `deleteValue` | idempotent                                      |
| `getKeysOfAllRecords(options?)`        | `getAllKeys`  | one page: `{ keys, lastEvaluatedKey? }`         |

Options: `scope`, one of `environment` by default, `workspace`, `team` and `invocation`; `teamScope`, a partition inside `team`, alphanumeric, up to 200 characters and strongly recommended with `team`; `ttl` in seconds, after which the record reads as absent; `secure`, an extra encryption layer that is slower; `denyUpdateOverwrite`; and `retryOn429`, an object `{ enabled, verbose, maxRetries }`, not a boolean, `enabled` and `verbose` `true` by default. Enabled, a rate-limited call is retried with growing waits, with no attempt limit unless `maxRetries` sets one: a non-negative integer, after which the 429 is thrown as a `ServiceError`, `0` meaning no retries. `maxRetries` needs `@sr-connect/record-storage` 1.2.0 or later and an older version ignores it, so update the package in the workspace first (Snapshot 2026-12-07); verbose, every retry writes a warning line to the console, and those lines count against the 1,000-line cap, so a burst of writes can use the cap up. Pass `retryOn429: { verbose: false }` for a loop of many writes, or `{ enabled: false }` to get the 429 as an error. Per-call options override instance options; `retryOn429` is merged field by field. `invocation` scope is auto-deleted and its TTL is capped at 20 minutes.

Keys: letters, digits, underscore, dash. Under 1024 bytes. Case-insensitive and stored lower-cased, so `Run-1` and `run-1` are one record and a listing gives back `run-1`. A `:`, `/`, `.` or space fails with HTTP 400 `Key can only contain alphanumeric characters, underscores and dashes.` Namespace with `_` or `-`: `mr-summary_${id}`.

Values: any JSON-serializable object, string, number, boolean or array, far larger than the event payload cap; a 6 MB string stored and read back fine in one probe (Snapshot 2026-10-08). A value from about 390 KB up is kept in object storage instead of the table, which the API hides; one call takes about 100 MB at most on the standard runtime. One agent read back 23 values of about 3 million JSON characters each in about 9 seconds in all (Snapshot 2026-10-16). Not `undefined`, `null` or a function. A `Date` comes back as a string, a `Map` or `Set` as `{}`.

Every operation throws `ServiceError` on a bad key, a failed call, a too-large value, exhausted capacity, or an existing record under `denyUpdateOverwrite`. The last carries no error code of its own: it is the 400 whose message starts `Record already exists in given scope`, so a create-if-absent tells "somebody else won" from a real failure by that message, and rethrows anything else. Fail closed: never wrap a storage call in a `catch` that returns the "proceed" value, because an idempotency guard whose `catch` says "allowed" cannot tell an outage from a key it can never write. Do not default to `team` scope unless the user asks.

Listing keys, continue on `lastEvaluatedKey` and never on the page size. A page holds as many keys as fit in a fixed amount of stored data, so its size changes with the size of the values, and a page can be empty with more to follow. Keys come back sorted:

```ts
let lastEvaluatedKey: string | undefined
do {
	const page = await getKeysOfAllRecords({ lastEvaluatedKey })
	// page.keys
	lastEvaluatedKey = page.lastEvaluatedKey
} while (lastEvaluatedKey)
```

## Triggering scripts

```ts
import { triggerScript } from '@sr-connect/trigger'

const { invocationId } = await triggerScript('ProcessData', {
	functionName: 'processChunk',
	payload: { issueKey: 'ABC-1' },
})
```

Schedules a separate invocation of the named script in the same environment and resolves once it is scheduled; the caller never sees the callee's return value. Await it anyway. Options: `functionName`, the default export when omitted; `payload`, sent as JSON, `{}` when omitted, a `Date` arriving as a string; and `retryOn429`, the same `{ enabled, verbose, maxRetries }` object as record storage's, with `maxRetries` needing `@sr-connect/trigger` 1.1.0 or later; an older version ignores it, so update the package in the workspace first (Snapshot 2026-12-07). Runs the deployed version, or the draft when nothing is deployed or the chain started from a manual run. Throws when the script is missing in the environment, the payload is too large, the chain exceeds 200, the team is at its invocation limit, or a 429 persists. A `functionName` the script does not export fails the callee, so look in its logs. Use it to chain batches past the 15-minute cap with progress in record storage, and to parallelize CPU-bound work, since `Promise.all` only parallelizes I/O.

When you need the return value, or need to run a script in another environment, workspace or team, use the CLI's `script trigger`, the REST API's trigger endpoint: `--wait` returns the value, capped at 20 seconds. Such a run counts as a manual run, so it is never queued and fails outright on a quota breach.

## Convert

`@sr-connect/convert`, in every workspace. Import functions singly, or the `Convert` namespace where the same functions drop the prefix, `Convert.textToBase64`.

```ts
convertBase64ToBuffer(base64: string): Uint8Array;
convertBase64ToText(base64: string, encoding?: TextEncoding): string;
convertBufferToBase64(buffer: ArrayBuffer, fastTransfer?: boolean): string;
convertBufferToText(buffer: ArrayBuffer, encoding?: TextEncoding, fastTransfer?: boolean): string;
convertTextToBase64(text: string, encoding?: TextEncoding): string;
convertTextToBuffer(text: string, encoding?: TextEncoding): Uint8Array;
convertTextToText(text: string, sourceEncoding: TextEncoding, targetEncoding?: TextEncoding): string;
convertArrayBufferToFormDataBuffer(...chunks: FormDataChunk[]): BufferedFormData; // { arrayBuffer, contentType }
```

Encodings default to `utf8`; `utf-16le` and `base64url` are among the options. `fastTransfer` consumes the buffer you pass.

## Fetch

`fetch<T>(url: string, init?)` returns `Promise<Response<T>>`. Not spec-compliant:

- URL string only. Options `method`, `headers`, `body`, `agent`.
- `body`: `string`, `ArrayBuffer`, `ArrayBufferView` or `FormData`. Not `Blob`; pass `blob.arrayBufferSync()`. `FormData` sets the multipart content type for you.
- A non-2xx status does not reject; check `response.ok`. A network failure rejects with `ServiceError` whose `service` is `Fetch`.
- The body can be read once. `response.json<J>()` takes a type parameter. That holds for script code, typed by `@sr-connect/runtime-types`; under the clone's `node/tsconfig.json`, which a test that imports a script runs with, `fetch` is Node's own, its `json()` takes none and returns `unknown`, so cast there.
- `Response.redirected` is always false, `url` empty, `type` `default`.
- `Headers` matches names case-insensitively, so `get('Content-Type')` and `get('content-type')` are the same entry. Response headers come back lower-case.
- No timeout. The platform puts no limit of its own on a request and `signal` is not an option; an `AbortController` exists but cannot cancel anything. A host that never answers holds the call until something upstream gives up, which one agent saw take about 120 seconds, or until the invocation's own limit ends the run. A poller reaching several hosts should budget for that: read `context.timeout`, stop issuing calls well before it runs out, and keep progress in record storage so the next run picks up after a hang.
- No `User-Agent` of the platform's own is sent, only the HTTP client's default. Some hosts refuse or throttle that; set `User-Agent` in `headers` for a host that wants one.
- A call that gets no response rejects with `ServiceError`, `service` `Fetch` and error code 10001, and the message names the cause. `HTTP call (Fetch API) failed because the ScriptRunner Connect service that makes the call ran out of memory, most likely because the response is too large` and `HTTP call (Fetch API) failed because the response is too large to return to the script` both mean the body is too big to bring back: fetch in smaller pages or date ranges, or use the vendor's export. One agent hit that on JSON exports of tens of MB, after about 10 seconds, while smaller pages of the same data came back fine. `HTTP call (Fetch API) failed because it timed out: the remote host took too long to send the full response` is the upstream limit the bullet on timeouts describes. `HTTP call (Fetch API) failed because the response body was stored but could not be read back` is worth one retry. Anything else is still `Error while performing HTTP call (Fetch API), please try again, if the issue persists please contact support`, a network failure among them (Snapshot 2026-10-16).
- `URL` properties are snapshots; mutating `searchParams` does not update `href`. Build the string and construct again.

Request headers the platform understands:

| Header                                                                               | Effect                                                                                                                                    |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `x-stitch-ignore-ssl-check`                                                          | Same as `agent.rejectUnauthorized: false`                                                                                                 |
| `x-stitch-store-body: true`                                                          | Store the response body server-side instead of returning it; the response carries `x-stitch-stored-body-id`. Implies `x-stitch-drop-body` |
| `x-stitch-stored-body-id`                                                            | On a later request, send the stored body as the request body                                                                              |
| `x-stitch-transform-stored-body`                                                     | `form-data` (default) or `embedded-base64`                                                                                                |
| `x-stitch-stored-body-form-data-file-name`, `-file-identifier`, `-additional-fields` | Multipart file name (default `file`), field name (default `file`), extra fields as `key:value;foo:bar;`    |
| `x-stitch-drop-body: true`                                                           | Send no body, for a service without `HEAD`                                                                                                |

Response header `x-stitch-time` is the milliseconds the remote call took. Never set `x-stitch-connection-id` yourself; managed APIs do.

### Mutual TLS and custom CAs

`agent: { rejectUnauthorized?, ca?, cert, key?, passphrase? }`, PEM strings or ArrayBuffers, arrays allowed; an indented template literal is fine, lines are trimmed. Setting `ca` replaces the default roots entirely. Keep certificates and keys in record storage with `secure: true`, or in a TEXT parameter under 4000 characters. A PASSWORD parameter does not work here, since it is only injected into HTTP bodies and headers.

### Hashing

There is no `crypto.subtle.digest`, so no plain SHA hash from the runtime, and `jose-browser-runtime` does not supply one. When the hash is only a fingerprint for change detection, an HMAC under a fixed key is deterministic and runs on what the runtime has:

```ts
const key = await crypto.subtle.importKey('raw', new TextEncoder().encode('fingerprint'), { name: 'HMAC', hash: 'SHA-256' }, false, ['sign'])
const mac = await crypto.subtle.sign('HMAC', key, new TextEncoder().encode(text))
const fingerprint = Array.from(new Uint8Array(mac), (b) => b.toString(16).padStart(2, '0')).join('')
```

When the exact digest matters, because another system computes it too, add a pure-JavaScript hash package that uses neither Node APIs nor `crypto.subtle`, and probe it with a throwaway script before relying on it; record the package and the result in the feedback notes.

### Signing a JWT

Signing uses `crypto.subtle.sign`, which the runtime has, so `jose-browser-runtime` from the package manager works. It is what the docs use; it is not on the verified list.

```ts
import { importPKCS8, SignJWT } from 'jose-browser-runtime'

const privateKey = await importPKCS8(privateKeyPem, 'RS256')
const jwt = await new SignJWT({ scope: 'read' })
	.setProtectedHeader({ alg: 'RS256' })
	.setIssuedAt()
	.setIssuer('urn:example:issuer')
	.setAudience('urn:example:audience')
	.setExpirationTime('2h')
	.sign(privateKey)
```

The private key comes from record storage or an environment parameter, never from source.

### Attachments and large bodies

Managed API attachment methods take `content` as `string` or `ArrayBuffer`:

```ts
const image = await (await fetch(url)).arrayBuffer()
await JiraCloud.Issue.Attachment.addAttachments({
	issueIdOrKey: 'ISSUE-1',
	body: [{ fileName: 'image.jpg', content: image }],
})
```

Through fetch, build the multipart body with the convert helper so the bytes are copied once; `Blob` and `FormData` copy several times:

```ts
import { Convert } from '@sr-connect/convert'

const form = Convert.arrayBufferToFormDataBuffer({ fileName: 'image.jpg', value: image })
await JiraCloud.fetch(`/rest/api/3/issue/${issueKey}/attachments`, {
	method: 'POST',
	body: form.arrayBuffer,
	headers: { 'X-Atlassian-Token': 'no-check', 'Content-Type': form.contentType },
})
```

Above about 100 MB the body will not fit in memory. Let the platform store and stream it; only the ID passes through the script. Works with `fetch` and the connection's `.fetch`, not with managed API methods:

```ts
const download = await JiraCloud.fetch(attachment.content, { headers: { 'x-stitch-store-body': 'true' } })
const storedBodyId = download.headers.get('x-stitch-stored-body-id')
if (!download.ok || !storedBodyId) {
	throw Error(`Download failed: ${download.status}`)
}
await JiraCloud.fetch(`/rest/api/3/issue/${issueKey}/attachments`, {
	method: 'POST',
	headers: {
		'X-Atlassian-Token': 'no-check',
		'x-stitch-stored-body-id': storedBodyId,
		'x-stitch-stored-body-form-data-file-name': attachment.filename,
	},
})
```

Base64 variant: `x-stitch-transform-stored-body: embedded-base64` and a body of your own with the marker `[storedBodyBase64]` exactly once. In `form-data` mode any body you pass is ignored.

## Packages

| Kind                                  | Pattern                                                     |
| ------------------------------------- | ----------------------------------------------------------- |
| Managed API, runtime build            | `@managed-api/<service>[-v<N>]-sr-connect`                  |
| Managed API, types and core           | `@managed-api/<service>[-v<N>]-core`                        |
| Shared managed API errors and helpers | `@managed-api/commons-core`                                 |
| App events                            | `@sr-connect/<app>`, types under `@sr-connect/<app>/events` |
| Generic HTTP events                   | `@sr-connect/generic-app/events/http`                       |

Those are shapes, not a way to derive a name. The two families spell the same app differently and neither follows
the app's display name, so a name guessed from the pattern is often a 404 and `package add` takes the string you
give it with no suggestion. Read the name out of this table, verified against the registry on 2026-09-13, with the Confluence Cloud v1 and Google Drive names added on 2026-10-08. An
empty events cell means the app publishes no event library and its listener, if it has one, is a generic HTTP
listener.

| App                         | Events library                      | Managed API, runtime build                                          |
| --------------------------- | ----------------------------------- | ------------------------------------------------------------------- |
| AWS                         |                                     | `@managed-api/aws-v1-sr-connect`                                    |
| Azure DevOps                | `@sr-connect/azure-devops`          | `@managed-api/azure-devops-v72-sr-connect`                          |
| Bitbucket Cloud             | `@sr-connect/bitbucket-cloud`       | `@managed-api/bitbucket-cloud-v2-sr-connect`                        |
| Bitbucket On-Premise        | `@sr-connect/bitbucket-on-premise`  | `@managed-api/bitbucket-on-premise-v1-sr-connect`                   |
| Confluence Cloud            |                                     | `@managed-api/confluence-cloud-v2-sr-connect`, v1: `@managed-api/confluence-cloud-sr-connect` |
| Confluence On-Premise       | `@sr-connect/confluence-on-premise` | `@managed-api/confluence-on-prem-v7-sr-connect`                     |
| Generic                     | `@sr-connect/generic-app`           | `@managed-api/generic-sr-connect`                                   |
| GitHub                      | `@sr-connect/github`                | `@managed-api/github-sr-connect`                                    |
| GitLab                      | `@sr-connect/gitlab`                | `@managed-api/gitlab-v4-sr-connect`                                 |
| Google Calendar             |                                     | `@managed-api/google-calendar-v3-sr-connect`                        |
| Google Drive                |                                     | `@managed-api/google-drive-v3-sr-connect`                           |
| Google Sheets               |                                     | `@managed-api/google-sheets-v4-sr-connect`                          |
| Jira Cloud                  | `@sr-connect/jira-cloud`            | `@managed-api/jira-cloud-v3-sr-connect`                             |
| Jira On-Premise             | `@sr-connect/jira-on-premise`       | `@managed-api/jira-on-prem-v8-sr-connect`                           |
| JSM Cloud                   |                                     | `@managed-api/jira-service-management-cloud-sr-connect`             |
| JSM Cloud Assets            |                                     | `@managed-api/jira-service-management-cloud-assets-sr-connect`      |
| JSM On-Premise              |                                     | `@managed-api/jira-service-management-on-premise-v4-sr-connect`     |
| JSM On-Premise Assets       |                                     | `@managed-api/jira-service-management-on-premise-assets-sr-connect` |
| Microsoft Teams             | `@sr-connect/microsoft`             | `@managed-api/microsoft-graph-v1-sr-connect`                        |
| monday.com                  | `@sr-connect/monday`                | `@managed-api/monday-v2026-10-sr-connect`                           |
| NetSuite                    | `@sr-connect/netsuite`              | `@managed-api/netsuite-v1-sr-connect`                               |
| Opsgenie                    | `@sr-connect/opsgenie`              | `@managed-api/opsgenie-sr-connect`                                  |
| Salesforce                  | `@sr-connect/salesforce`            | `@managed-api/salesforce-v57-sr-connect`                            |
| ServiceNow                  | `@sr-connect/servicenow`            | `@managed-api/service-now-sr-connect`                               |
| Slack                       | `@sr-connect/slack`                 | `@managed-api/slack-sr-connect`                                     |
| Statuspage                  | `@sr-connect/statuspage`            | `@managed-api/statuspage-v1-sr-connect`                             |
| Tempo Cloud                 |                                     | `@managed-api/tempo-cloud-v4-sr-connect`                            |
| Tempo Planner On-Premise    |                                     | `@managed-api/tempo-planner-on-premise-v1-sr-connect`               |
| Tempo Timesheets On-Premise |                                     | `@managed-api/tempo-timesheets-on-premise-v4-sr-connect`            |
| Trello                      |                                     | `@managed-api/trello-sr-connect`                                    |
| Zendesk                     | `@sr-connect/zendesk`               | `@managed-api/zendesk-v2-sr-connect`                                |
| Zoom                        | `@sr-connect/zoom`                  | `@managed-api/zoom-v2-sr-connect`                                   |

The traps worth naming, because each one looks like a typo and is not: ServiceNow is `servicenow` in the events
family and `service-now` in the Managed API one; Jira On-Premise is `jira-on-premise` against `jira-on-prem`;
Microsoft Teams is `microsoft` against `microsoft-graph-v1`; and Tempo Planner On-Premise is `v1` where its
Timesheets sibling is `v4`. The `-core` package for types is the runtime name with `-sr-connect` replaced by
`-core`, so `@managed-api/service-now-core`.

An app can publish more than one Managed API, which a workspace can carry beside the main one; Confluence Cloud's v1
package above is one, and the app's file under `references/product-gotchas/` names the others where they matter. `package list` reports what a given workspace actually has, and
`package list-npm-versions <name>` answers whether a name exists at all without credentials or an instance, which
is how to check a name this table does not carry.

Always present: `@sr-connect/runtime-types`, which supplies the globals and `Context` with no import, `@sr-connect/convert`, `@sr-connect/record-storage`, `@sr-connect/trigger`. For local Node runs, `@sr-connect/node-runtime-types` declares `Context` alone and is wired through `node/tsconfig.json`.

Event libraries and managed API packages arrive in `package.json` when the listener or API connection is created: an API connection brings the Managed API package it was created with, and an event listener brings its app's events library. Do not `package add` them as well. `package add` is for two cases:

- A third-party library, always.
- A Managed API or events package the workspace needs when it does not need to use the matching API connection or event listener directly. Examples: the app's Managed API class wired to a Generic connector's API connection by passing its `connectionId`, as "A Managed API on a Generic connector" shows, or `@sr-connect/jira-cloud` for its ADF type in a workspace that calls Jira Cloud but has no Jira Cloud listener.

To see which packages a connection or listener brought, check `package list` after creating it.

Third-party packages must be added through `package add` before a script can import them; installing locally only serves local tooling, which belongs in `devDependencies`. ESM imports only. Add `@types/<name>` beside a package without its own types. The runtime is not Node, so prefer isomorphic packages built on web standards; see https://wintertc.org.

Verified third-party packages, from the product's package manager. A pinned version is known to work; unpinned means latest. Anything else is unverified and may not run.

| Package                         | Version       | Use                             |
| ------------------------------- | ------------- | ------------------------------- |
| `dayjs`                         | latest        | dates                           |
| `validator`, `@types/validator` | latest        | string validation               |
| `ulid`                          | 2.4.0         | sortable unique IDs             |
| `fast-xml-parser`               | 4.5.3         | XML                             |
| `gql-query-builder`             | latest        | hand-built GraphQL              |
| `yaml`                          | 2.6.1         | YAML                            |
| `entities`                      | latest        | HTML entities                   |
| `promise-throttle-all`          | latest        | concurrency limit over promises |
| `slack-block-builder`           | latest        | Slack Block Kit                 |
| `chai`, `@types/chai`           | 6.0.1, latest | assertions                      |
| `fflate`                        | 0.8.3         | unzip, `unzipSync` (one agent, 2026-11-02: a 400 KB zip of 92 entries in about 2 s) |

After writing something complex by hand, offer to replace it with one of these.

## Logging and troubleshooting

`console.*` writes to the invocation log and the runtime formats objects, so pass them as arguments, never `JSON.stringify`: `console.log('User:', user)`. One entry per fact, label first when there are more than three fields. Log sparingly; 1,000 lines per invocation is the cap. Uncaught errors get a stack trace for free; unawaited rejections get nothing.

Where to look: the invocation log for the thrown error and console output; the HTTP log for every outbound request and response with `x-stitch-time`; the audit log for configuration changes; then replay the invocation or fire a test payload to reproduce with known input. `console.time`/`timeEnd` measure your own code in milliseconds; `performance.now()` is in seconds.

## Workspace README

Write it for the person who sets up and runs the integration in the product, not for a developer. No implementation detail, no local tooling, no mention of the CLI or of an agent. Script names without `scripts/` and without `.ts`, the way the product shows them. Keep an existing README's structure and add missing sections. Add the changelog only on a later significant change.

Pinned packages is the one section a later reader cross-references against `package list`. Every package held below latest goes in it with the version and the reason, whether the verified table above pins it or the user asked for it. Omit the section when nothing is pinned.

```markdown
# Integration name

## Overview

What is integrated, what triggers it, what it does, why.

## Setup

### Connectors

Required connectors by name and app.

### API connections

Each connection and the connector it links to.

### Event listeners

Each listener, its connector, the script it runs, the webhook to register on the app side.

### Scheduled triggers

Each trigger, its script, the recommended schedule; schedules run in UTC.

### Parameters

Every parameter with type, description, an example value, any security note.

## Usage

How to trigger it, how to verify it worked, how to test.

## Considerations

Rate limits, data volume, security, known limitations. Omit if empty.

### Pinned packages

Each package held at a version other than latest, the version, and why. Omit if none.

## Troubleshooting

Where to look in the product's logs, common configuration mistakes, checks on the app side.

## Changelog

### YYYY-MM-DD

One entry per day.
```
