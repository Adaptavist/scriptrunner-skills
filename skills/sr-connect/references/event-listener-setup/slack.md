# Slack

Listener type APP, 102 event types in three families: Slack events (`Message Channels`, `Reaction Added`, `Team Join` and the like), interactive components (`Block Actions`, `Message Action`, `Shortcut`, `View Submission`, `View Closed`) and `Slash Command`. Snapshot 2026-12-04 from the web application's setup dialog, checked against Slack's app settings the same day, with the payloads of the new event types captured from a test app; earlier cross-check 2026-09-14 against https://docs.slack.dev/apis/events-api/ and https://docs.slack.dev/authentication/verifying-requests-from-slack.

## Before you hand over

`event-listener get -e <env> <listenerId>` for `webhookUrl`, `setupUrl` and `connectorId`. `connectionRequired` is true: a Slack listener without a connector receives nothing, and the connector must be authorized, because Slack's request verification runs against the signing secret stored with it. `connector get <connectorId>` reports `baseUrl` as the app's configuration page, `https://api.slack.com/apps/<APP_ID>`; that is the page every step below starts from, and it says nothing about which workspace is production.

## Deep links

Off `baseUrl`:

- Slack events: `<baseUrl>/event-subscriptions`
- Interactive components and shortcuts: `<baseUrl>/interactive-messages`
- Slash commands: `<baseUrl>/slash-commands`

Without a base URL, `https://api.slack.com/apps`, then the app.

## Steps

First, for every family: "If the page says Socket Mode is enabled, open Socket Mode under Settings and switch Enable Socket Mode off."

Slack event:

1. Open "Event Subscriptions" and switch events on.
2. Paste the webhook URL into "Request URL". Slack posts a `url_verification` challenge to it at once and the platform answers; the field shows "Verified". If it fails, "Retry"; if it fails again the connector is probably unauthorized.
3. Under "Subscribe to bot events", "Add Bot User Event", and add the event the listener was created for. Slack spells it in lower case with a dot for a subtype, `message.channels`, `reaction_added`, `team_join`. The SRC event type name is the same words in title case, `Message Channels`. The dialog prints Slack's spelling. Fifteen types are workspace events, which Slack lists only under "Subscribe to events on behalf of users" with "Add Workspace Event": `App Deleted`, `App Installed`, `App Requested`, `App Uninstalled Team`, `Dnd Updated`, `Group Close`, `Group Open`, `Im Close`, `Im Created`, `Im Open`, `Invite Requested`, `Star Added`, `Star Removed`, `Subteam Self Added`, `Subteam Self Removed`. `App Installed` needs an app installed at organization level. `App Deleted` and `App Uninstalled Team` need an organization-level app with the `admin.apps:read` user scope, and report other apps in the organization, not the app itself. `Message` has no subscription of its own: add `message.channels`, `message.groups`, `message.im` or `message.mpim` for the conversation types wanted; Slack sends each as `type: "message"` with a `channel_type`. `App Rate Limited` needs no subscription: Slack posts `app_rate_limited` to the Request URL by itself once the app would receive more than 30,000 events in an hour from a single workspace; the page still needs at least one subscribed event before it can be saved.
4. "Save Changes". Slack may ask to reinstall the app so the new bot scopes take effect; do it.

Interactive component:

1. Open "Interactivity & Shortcuts" and switch "Interactivity" on.
2. Paste the webhook URL into "Request URL". Slack does not verify this one. "Save Changes".
3. For a `Shortcut` event, "Create New Shortcut" under "Shortcuts", fill in the name, description and callback ID, "Create", "Save Changes".

Slash command:

1. Open "Slash Commands", "Create New Command", or edit an existing one.
2. "Command", beginning with `/`. Paste the webhook URL into "Request URL". "Short Description", optionally "Usage Hint". "Save".

Every Slack request expects an answer within three seconds. The platform acknowledges before the script runs, but it does not always make it inside Slack's window; when it does not, the user who typed the slash command or clicked the button sees Slack's generic "request timed out" message. The script still runs, and whatever it sends back through the Slack API connection still lands in the channel, so the user sees a misleading error followed by the real result. Say so in the handoff so nobody debugs a working integration. A script that must reply in-channel always does so through the Slack Managed API, not through the response.

## Filter on the app side

A Slack app has one Request URL, so every event the app is subscribed to reaches the one listener at that URL, whatever event type the listener was created with; the event type only sets the script's import and the test payload. The script's `event` parameter is Slack's envelope, with the event itself under `event.event`. A script on an app with several subscriptions checks `event.event.type` first; `app_rate_limited` is the exception, its type is at `event.type`. Slack sends every event of that type the bot can see, in every channel the app is in; there is no channel or team filter on the app configuration. In the script, check `event.event.channel` (`event.event.item.channel` for reactions), `event.team_id` and, for `message.*` events, `event.event.subtype` and `event.event.bot_id`, so the bot does not react to its own messages. Read the channel ID from a parameter. Interactive components carry `callback_id`, `action_id` or `block_id`; a slash command carries `command` and `text`.

## Secure it

Slack signs every request with the app's "Signing Secret" from the "Basic Information" page: `X-Slack-Signature` is `v0=` and the HMAC-SHA256 of `v0:<X-Slack-Request-Timestamp>:<body>`. The platform checks this against the signing secret the connector holds, before the script runs; no further action is needed beyond keeping the connector authorized, and nothing goes in the code. A request that fails verification never reaches the script. Slack publishes no address list.

## Known differences from the setup dialog

None on the snapshot date.

## Verify before trusting

The event's exact spelling in Slack's list, the three page paths, and whether the app has been reinstalled after the scopes changed. A "Request URL" that will not verify means the connector, not the URL.
