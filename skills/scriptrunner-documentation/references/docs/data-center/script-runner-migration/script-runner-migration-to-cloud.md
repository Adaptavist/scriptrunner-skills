# ScriptRunner Migration to Cloud

- Platform: data-center
- Space: SR4JS
- Hierarchy: ScriptRunner Migration
- Doc ID: doc-sr4js-17aa3b03-308d-4077-b257-db479064eed3-e491386e6ccdce76
- Source: https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud

Understand key feature and platform differences for migration, and access guidance and tools to help you rewrite and deploy scripts successfully.

This section provides you with the steps required to move from ScriptRunner for Jira Server/Data Center to Cloud. It also offers guidance on the differences between the two versions of ScriptRunner and provides some details on rewriting scripts and using alternatives.

Before you migrate, make sure you're on a supported version of ScriptRunner for Jira Data Center. See [Check your ScriptRunner version](https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud/migration-checklist#check-your-scriptrunner-version--en).

CAUTION: Feature Differences

ScriptRunner for Jira Cloud does not have the same feature set as the Server/Data Center version. You can learn about the parity for each individual ScriptRunner for Server/Data Center feature in our [Feature Parity table](script-runner-migration-to-cloud/feature-parity-and-script-alternatives.md). We also provide details on workaround script/function alternatives where there is currently no parity with Cloud.

Note: REST APIs

Scripts in Jira Cloud do not execute within the same process as Jira Server and so must interact with Jira using the [REST APIs](https://docs.adaptavist.com/sr4jc/latest/get-started/technical-background#rest-apis--en) rather than the JAVA APIs.

-   [Platform Differences between ScriptRunner for Jira Server/DC and Jira Cloud](script-runner-migration-to-cloud/platform-differences-between-script-runner-for-jira-server-dc-and-jira-cloud.md)
-   [Feature Parity and Script Alternatives](script-runner-migration-to-cloud/feature-parity-and-script-alternatives.md)
-   [Migration Checklist](script-runner-migration-to-cloud/migration-checklist.md)
-   [Rewrite Scripts for Cloud Hints and Tips](script-runner-migration-to-cloud/rewrite-scripts-for-cloud-hints-and-tips.md)
-   [Troubleshoot ScriptRunner Migration](script-runner-migration-to-cloud/troubleshoot-script-runner-migration.md)
-   [GDPR Migration](script-runner-migration-to-cloud/gdpr-migration.md)

Tip: Try our migration tools!

The [ScriptRunner Migration Suite](../../migration-suite/uncategorized/s/script-runner-migration-suite-web-app.md) is a set of tools that helps you plan, analyze, convert, and deploy scripts with confidence, significantly reducing manual migration effort. It supports your expertise rather than replacing it.

If you have any questions, need help, or would like to request access, the quickest way to get assistance is through our [dedicated support portal](https://the-adaptavist-group-support.atlassian.net/servicedesk/customer/portal/1069).
