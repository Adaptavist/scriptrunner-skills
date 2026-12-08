# Scripted Fields

- Platform: cloud
- Space: SR4JC
- Hierarchy: Features
- Doc ID: doc-sr4jc-5e8d9879-7974-48ee-bc10-81f6e334b6a4-57aff6314797a6d6
- Source: https://docs.adaptavist.com/sr4jc/latest/features/scripted-fields

Scripted fields let you use Groovy scripts to calculate and display dynamic values in Jira issues.

|  |  |
| --- | --- |
|  | Migrating from ScriptRunner for Jira Server/DC to Cloud? Check out our [ScriptRunner Migration to Cloud](../uncategorized/s/script-runner-migration-to-cloud.md) section. |

## Before you start

|  |  |
| --- | --- |
|  | Visit ScriptRunner HQ to see example scripts.<br>[ScriptRunner HQ website](https://www.scriptrunnerhq.com/help/example-scripts?ScriptRunner%5BrefinementList%5D%5Bapp%5D%5B0%5D=script-runner-jira&amp;ScriptRunner%5BrefinementList%5D%5Bfeature%5D%5B0%5D=script-fields&amp;ScriptRunner%5BrefinementList%5D%5Bplatform%5D%5B0%5D=cloud) |
|  | Watch our Scripted Fields demo video.<br>[Scripted Fields demo](https://www.youtube.com/watch?v=t3gnI11MBOU) |

Tip: Remember, our scripts are written in Groovy! Check out our page on [Scripting in ScriptRunner for Jira Cloud](../get-started/scripting-in-script-runner-for-jira-cloud.md) for tips.

## What are Scripted Fields?

You can use ScriptRunner for Jira Cloud's _Scripted Fields_ to customise how the information for a work item is displayed_._ They enable you to display information that would otherwise be unavailable for a work item by calculating or amalgamating data from one or more existing fields. Check out our [examples](https://docs.adaptavist.com/sr4jc/latest/features/scripted-fields/example-scripted-fields) for more details.

Tip: Remember! Scripted Fields appear on your screens when you assign their associated custom fields to the relevant screen. This is only possible if you have already added custom fields within your Jira admin settings.

Note: Add-on User

All scripted fields are executed as the add-on user. The add-on user is the user who is created for the add-on app and has permissions granted for that add-on. The add-on user is automatically generated upon [ScriptRunner installation](../get-started/installation.md) and added to the Atlassian-addon-group permission group. You can refer to Atlassian's [documentation](https://support.atlassian.com/jira-software-cloud/docs/how-do-jira-permissions-work/#Permissionsoverview-Typesofpermissions) on permissions for Cloud.

Scripts written for Scripted Fields are always executed as the add-on user and, as such, will have the correct set of permissions granted. However, if the permission schemes are changed for the Atlassian-addon-group, then there is a possibility that Scripted Fields will not work as intended.

## How to use Scripted Fields

Note: How script listeners and scripted fields trigger each other

When a work item is updated, Jira sends ScriptRunner an issue\_updated event. What happens next depends on what made the change:

-   ScriptRunner saves a scripted field's value. ScriptRunner ignores the resulting event. It doesn't run the scripted field again, and it doesn't run any [script listeners](https://docs.adaptavist.com/sr4jc/latest/features/script-listeners#what-are-script-listeners--en) set up for work item update events.
-   A script listener updates a work item. Any scripted fields on that work item run once. Their update sends one more issue\_updated event, and ScriptRunner ignores it.
-   A scripted field's script updates the work item itself, for example by setting another field. Jira treats this as a normal update. Script listeners for work item updates run, and the scripted fields on the work item are calculated again. That can repeat in a loop, so ScriptRunner stops the scripted field after two runs.

Scripted Fields are a type of calculated field, allowing you to display a calculated custom field using ScriptRunner scripts that run when a work item is viewed. It's good practice to keep these scripts as simple as possible to reduce loading time. The Scripted Fields feature allows you to update work items in bulk.

Currently, scripted field results are only updated when viewing a work item and also when a work item that contains a scripted field is updated. This means that they must be reloaded or modified as they do not update dynamically. Please keep this in mind when using scripted fields in JQL filters.

Scripted Fields work by using the same process as other scripts, such as [Script Listeners](script-listeners.md), where you write code that executes REST API calls to either the Jira Cloud Rest API or your own external REST API call.
