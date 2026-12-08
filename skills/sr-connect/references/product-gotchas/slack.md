# Slack

What a script meets at run time when it calls Slack or handles its events. Snapshot 2026-11-25, read from `@managed-api/slack-core` 2.4.0 and Slack's method reference. Load this file only when a script calls Slack's API or handles its events. Authorizing the connector is `references/connector-setup/slack.md`; registering the events is `references/event-listener-setup/slack.md`.

## The vendor API

Slack reports most failures in the body of a 200: `{ "ok": false, "error": "channel_not_found" }`. A status check alone passes them; read `ok`.

Some methods take only a user token. `users.profile.set`, which sets a person's status, needs a user token (`xoxp-`) with the `users.profile:write` scope (https://docs.slack.dev/reference/methods/users.profile.set). The Slack connector holds a bot token only, so a status change goes through a Generic connector carrying a user token, set up as the fixed-key alternative in `references/connector-setup/slack.md` describes. Check a method's token types on its reference page before reaching for the Slack connector.

## The Managed API

`@managed-api/slack-sr-connect`. Because of the 200-with-an-error shape, the package adds its own error beside the common ones: `SlackError`, from `@managed-api/slack-core/common`, carrying `response` with that body. Slack's error code is the error's `message`: the package throws `new SlackError(res, body.error)`, and the body on `response` is private in the type and already read by then, so branch on `error.message === 'users_not_found'` and not on the body. Catch it with `instanceof SlackError`, or handle it in `errorStrategy` with `handleSlackError`, which sits beside the `handleHttp*` members. Every path the package sends starts with `/api/`, `/api/chat.postMessage` for example, so on a Generic connector the base URL is `https://slack.com`. Block Kit builders ship in the core package, `createSectionBlock`, `createActionsBlock` and the rest from `@managed-api/slack-core/blockKit`; `slack-block-builder` on the verified list in `references/scripting.md` is the alternative.

## Event types

The platform drops any event whose `event` carries a `bot_id` before the script runs: a script never sees its own bot's messages, nor another app's. The check does not look inside `message_changed`, whose `bot_id` sits in `event.event.message`, so a script that handles edits checks that itself. Every `message.*` subscription delivers the same `message` event; `channel_type` says where it came from. Which event types the listener offers, interactive Block Actions and View Submission among them, is in `references/event-listener-setup/slack.md`.

## Verify before trusting

`node_modules/@managed-api/slack-core/common.d.ts` for `SlackError`, `errorStrategy.d.ts` for the handler name, and `errorStrategy.js` for what becomes the message.
