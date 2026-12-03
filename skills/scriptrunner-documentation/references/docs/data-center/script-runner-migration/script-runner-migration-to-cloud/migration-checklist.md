# Migration Checklist

- Platform: data-center
- Space: SR4JS
- Hierarchy: ScriptRunner Migration > ScriptRunner Migration to Cloud
- Doc ID: doc-sr4js-d9d8584a-23ab-4642-95c1-2a00b47a3fdb-18d152b6a2555221
- Source: https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud/migration-checklist

Use this checklist to plan, execute, and validate your migration to ensure a smooth and successful transition.

## ✅ Familiarize yourself with Atlassian's migration documentation

Before proceeding, we recommend familiarizing yourself with Atlassian's [Cloud Migration Guide](https://www.atlassian.com/migration/plan/cloud-guide) and preparing your Jira instance according to Atlassian's recommendations. This checklist is designed to guide you through migrating ScriptRunner for Jira from Data Center (DC) to Cloud. While it focuses specifically on ScriptRunner for Jira, some tasks may overlap with Atlassian's general migration recommendations.

Tip: 🚀 Need help with your migration?

Check out what our [Development Services](https://www.adaptavist.com/solutions/development-services) team have to offer, or [contact us](https://www.scriptrunnerhq.com/about/contact).

## ✅ Learn about the differences between DC and Cloud

Use these resources to learn about feature parity and platform differences between the two products:

-   [Migration Cheat Sheet](https://www.scriptrunnerhq.com/locker/migration-cheat-sheet)
-   [Platform Differences between ScriptRunner for Jira Server/DC and Jira Cloud](platform-differences-between-script-runner-for-jira-server-dc-and-jira-cloud.md)
-   [Feature Parity and Script Alternatives](feature-parity-and-script-alternatives.md)
-   [JQL query comparison](https://docs.adaptavist.com/sr4jc/latest/features/scriptrunner-enhanced-search/comparison-with-scriptrunner-for-jira-server)
    

Note: REST APIs

Scripts in Jira Cloud do not execute within the same process as Jira DC and so must interact with Jira using the [REST APIs](https://docs.adaptavist.com/sr4jc/latest/get-started/technical-background#rest-apis--en) rather than the JAVA APIs.

## ✅ Prepare

Tip: Try our migration tools!

The [ScriptRunner Migration Suite](../../../migration-suite/uncategorized/s/script-runner-migration-suite-web-app.md) is a set of tools that helps you plan, analyze, convert, and deploy scripts with confidence, significantly reducing manual migration effort. It supports your expertise rather than replacing it.

If you have any questions, need help, or would like to request access, the quickest way to get assistance is through our [dedicated support portal](https://the-adaptavist-group-support.atlassian.net/servicedesk/customer/portal/1069).

### Check your ScriptRunner version

ScriptRunner for Jira Cloud now runs on Atlassian Forge. To migrate with the Jira Cloud Migration Assistant (JCMA) to the latest version of ScriptRunner for Jira Cloud, you need ScriptRunner for Jira DC 10.21.0 or later, or 9.47.0 or later.

If you're on an earlier version, check the table below and take the action for your version before you migrate. Otherwise, your migration may fail.

| ScriptRunner for Jira DC version | JCMA support | Before you migrate |
| --- | --- | --- |
| 10.21.0 or later, 9.47.0 or later | Supported | No action needed. JCMA migrates your data straight to the latest version of ScriptRunner for Jira Cloud. |
| 10.20.x, 9.43.0-9.46.x | Supported | Upgrade ScriptRunner for Jira DC, or turn on the dark feature, or downgrade ScriptRunner for Jira Cloud to version 55.0.0 and upgrade it again after migration. |
| 10.0.0-10.19.x, 9.1.0-9.42.x | Supported | Upgrade ScriptRunner for Jira DC, or downgrade ScriptRunner for Jira Cloud to version 55.0.0 and upgrade it again after migration. |
| 8.18.0 or later 8.x versions | Not covered by our [support policy](https://www.scriptrunnerhq.com/support-policy), but may work | Upgrade ScriptRunner for Jira DC, or downgrade ScriptRunner for Jira Cloud to version 55.0.0 and upgrade it again after migration. |
| Earlier than 8.18.0 | Not supported | Upgrade ScriptRunner for Jira DC to a supported version. |

We recommend upgrading ScriptRunner for Jira DC if you can. You can then migrate straight to the latest version of ScriptRunner for Jira Cloud, without downgrading and upgrading the Cloud app.

Note: The move to Forge doesn't change the process or the data ScriptRunner shares with JCMA. If you've tested a migration before, expect the same results.

If you're on ScriptRunner for Jira DC 10.20.x or 9.43.0-9.46.x and can't upgrade, a Jira administrator can turn on the `scriptrunner.forge.sr-jira-cloud` dark feature site-wide. To find out how, see Atlassian's [Manage dark features in Jira Data Center](https://support.atlassian.com/jira/kb/manage-dark-features-in-jira-data-center/) article. Then run the app migration in JCMA. If you've already started a migration, cancel it instead of retrying it. In Jira Cloud, delete the projects from that migration, along with their workflows and workflow schemes. Then create a new migration plan that includes your projects and ScriptRunner. JCMA migrates your data straight to the latest version of ScriptRunner for Jira Cloud.

On any supported version, if you can't upgrade ScriptRunner for Jira DC, you can downgrade ScriptRunner for Jira Cloud before you migrate:

1.  Raise a ticket at [Atlassian Support](https://support.atlassian.com/contact/), select Migration Support, and quote ticket ECOSYS-168993 so Atlassian has context.
    
    Note: Only Atlassian Migration Support can downgrade ScriptRunner for Jira Cloud, so make sure you select Migration Support when you raise your ticket.
    
2.  Ask Atlassian Migration Support to downgrade ScriptRunner for Jira Cloud to version 55.0.0.
3.  Run your migration.
    
    If you've already started a migration, cancel it instead of retrying it. In Jira Cloud, delete the projects from that migration, along with their workflows and workflow schemes. Then create a new migration plan that includes your projects and ScriptRunner.
    
4.  After your migration, ask Atlassian Migration Support to upgrade ScriptRunner for Jira Cloud to the latest version.

### Back up your instance

Start by backing up your current DC environment, including all scripts and configurations.

### Create a migration plan

Follow these steps to create a tailored migration plan for a smooth cloud transition:

1.  Review your current instance:
    
    Thoroughly review your current DC instance. Decide whether you need to migrate everything or declutter your instance. See our [Audit Your Jira Instance Using ScriptRunner](../../best-practices/audit-your-jira-instance-using-script-runner.md) page for a checklist that guides you through auditing parts of your instance.
    
    Tip: You can use the [Script Registry](https://docs.adaptavist.com/sr4js/latest/features/script-registry) to export all scripts and configurations on your instance.
    
2.  Evaluate script requirements:
    
    Determine which scripts can be directly rewritten for the cloud environment and which ones will require alternative solutions. This step is crucial for understanding the scope of work needed for the migration. See our [Rewriting Scripts for Cloud](rewrite-scripts-for-cloud-hints-and-tips.md) page for details on how to review your instance and prepare your scripts.
    
    CAUTION: Make sure you have a migration path for each script and that you have an alternative solution for the scripts that can't be migrated.
    
    Note: Be aware that some of the steps on the [Rewriting Scripts for Cloud](rewrite-scripts-for-cloud-hints-and-tips.md) page may overlap with the guidance provided here.
    
3.  Develop a detailed migration plan:
    
    With the insights gained from reviewing and evaluating your scripts, develop a comprehensive migration plan. This plan should include:
    
    -   Timelines: Set realistic timelines for each phase of the migration, considering the complexity of script preparation and rewriting.
        
        Warning: ScriptRunner Enhanced Search Initial Synchronisation Estimate
        
        ScriptRunner JQL functions have been implemented as [Enhanced Search](../../../cloud/features/script-runner-enhanced-search.md) within ScriptRunner for Jira Cloud. After installation, an initial JQL Keyword sync is required, which may take several days depending on your instance size (for example, 5.8 days for 1 million issues). Factor this sync time into your migration plan and consult our [Enhanced Search documentation](https://docs.adaptavist.com/sr4jc/latest/features/scriptrunner-enhanced-search/scriptrunner-enhanced-search-jql-keywords-synchronization#jql-keyword-synchronisation--en) for more details.
        
    -   Resources: Identify and allocate the necessary resources, including personnel, tools, and budget, to support the migration process.
    -   Responsibilities: Clearly define roles and responsibilities for all stakeholders involved in the migration to ensure accountability and smooth execution.
    

## ✅ Install ScriptRunner for Jira Cloud

Note: Skip this step if you have already done it!

Install ScriptRunner for Jira Cloud as described on our [Installation](../../../cloud/get-started/installation.md) page.

## ✅ Rewrite your scripts

Migration from Scriptrunner for Jira DC to ScriptRunner for Jira Cloud will require your scripts to be rewritten. This is because the APIs and programming models differ significantly between Jira Data Center and Jira Cloud.

See our detailed guide on [Rewriting Scripts for Cloud](rewrite-scripts-for-cloud-hints-and-tips.md).

## ✅ Rewrite your saved ScriptRunner JQL query filters

Both versions of ScriptRunner use JQL Functions. However, this feature has been implemented as [Enhanced Search](https://docs.adaptavist.com/db/organizations/adaptavist/repositories/production/content/documents/Adaptavist_Content/ScriptRunner/ScriptRunner_for_Jira_Cloud_SR4JC/topics/scriptrunner_enhanced_search.dita) within ScriptRunner for Jira Cloud. You might need to rewrite your saved JQL query filters that use ScriptRunner JQL functions.

Note: JCMA and ScriptRunner JQL functions

[Jira Cloud Migration Assistant](https://marketplace.atlassian.com/apps/1222010/jira-cloud-migration-assistant?hosting=datacenter&tab=overview&_gl=1*l8m3e8*_gcl_aw*R0NMLjE3NDQ3MDg1NDIuQ2owS0NRandoX2lfQmhDekFSSXNBTmltZW9FQXlzOUxmdG81Zm1UeHVEdEVMTXFZbUtIQU5OWHZrUHBhbzZxblZjQ0c5T0lHSThBZVVWc2FBbkZURUFMd193Y0I.*_gcl_au*NjI2MTU5MDguMTc1MDA2MDUzNw..*_ga*MTYzNTU0NTI3OC4xNzQyMjI2ODg5*_ga_C6V1F2HSMM*czE3NTAzMTkyMzIkbzkzNiRnMSR0MTc1MDMyNTAwMSRqNjAkbDAkaDM3NTg2NTkzNQ..) (JCMA) is an Atlassian app created to help with migrations from Data Center to Cloud. If you use JCMA to migrate, filters containing ScriptRunner JQL functions will be automatically migrated if equivalent Enhanced Search functions exist. Filters with non-equivalent ScriptRunner JQL functions will be deleted during migration.

To rewrite your ScriptRunner JQL query filters:

1.  Identify all saved JQL query filters that use ScriptRunner JQL functions.
    
    Tip: Most ScriptRunner for Jira JQL functions require the `issueFunction` prefix, making them easier to identify. See our [Included JQL Functions](https://docs.adaptavist.com/sr4js/latest/features/jql-functions/included-jql-functions) documentation for a complete list of ScriptRunner JQL functions.
    
2.  Identify any filters owned by deactivated users. Transfer these to active Jira users before migrating, or the filters will not work in Cloud.
3.  Identify any ScriptRunner queries that do not have equivalent Enhanced Search functions. These are the filters you will have to rewrite.
    
    Tip: See the following documentation to help you rewrite your saved JQL query filters:
    
    -   [JQL Functions Feature Parity](https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud/feature-parity-and-script-alternatives#jql-functions--en)
    -   [JQL Query Comparison](https://docs.adaptavist.com/sr4jc/latest/features/scriptrunner-enhanced-search/comparison-with-scriptrunner-for-jira-server#comparison-with-scriptrunner-for-jira-server--en__jql-query-comparison)
    -   [Enhanced Search Training](../../../cloud/training/course-script-runner-for-jira-cloud-for-beginners/1-4-module-enhanced-search.md)
    
4.  Prepare versions of your filters to work with the Enhanced Search feature in ScriptRunner for Jira Cloud.

## ✅ Migrate your data

You can migrate your data either manually or using the [Jira Cloud Migration Assistant](https://marketplace.atlassian.com/apps/1222010/jira-cloud-migration-assistant?hosting=datacenter&tab=overview&_gl=1*l8m3e8*_gcl_aw*R0NMLjE3NDQ3MDg1NDIuQ2owS0NRandoX2lfQmhDekFSSXNBTmltZW9FQXlzOUxmdG81Zm1UeHVEdEVMTXFZbUtIQU5OWHZrUHBhbzZxblZjQ0c5T0lHSThBZVVWc2FBbkZURUFMd193Y0I.*_gcl_au*NjI2MTU5MDguMTc1MDA2MDUzNw..*_ga*MTYzNTU0NTI3OC4xNzQyMjI2ODg5*_ga_C6V1F2HSMM*czE3NTAzMTkyMzIkbzkzNiRnMSR0MTc1MDMyNTAwMSRqNjAkbDAkaDM3NTg2NTkzNQ..) (JCMA). We recommend using JCMA when migrating an instance with ScriptRunner from DC to Cloud.

### Manually migrate ScriptRunner

You can now recreate all your custom scripts and scriptrunner configurations in ScriptRunner for Jira Cloud. To manually migrate to Cloud:

-   Utilize your previously prepared scripts to recreate your custom configurations in ScriptRunner for Jira Cloud.
-   Implement your revised JQL functions using Enhanced Search in ScriptRunner for Jira Cloud.
-   Address each ScriptRunner feature individually, such as behaviours, listeners, and scheduled jobs.
-   Identify and resolve any dependencies that may not be directly available in the Cloud version.
-   Consult the [Platform Differences between ScriptRunner for Jira Server/DC and Jira Cloud](platform-differences-between-script-runner-for-jira-server-dc-and-jira-cloud.md) and [Feature Parity and Script Alternatives](feature-parity-and-script-alternatives.md) documentation during this process to address any Cloud-specific considerations.

### Migrate ScriptRunner with Jira Cloud Migration Assistant

CAUTION: Before you migrate, make sure you're on a supported version of ScriptRunner for Jira DC. See [Check your ScriptRunner version](https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud/migration-checklist#check-your-scriptrunner-version--en).

When using [JCMA](https://marketplace.atlassian.com/apps/1222010/jira-cloud-migration-assistant?hosting=datacenter&tab=overview&_gl=1*l8m3e8*_gcl_aw*R0NMLjE3NDQ3MDg1NDIuQ2owS0NRandoX2lfQmhDekFSSXNBTmltZW9FQXlzOUxmdG81Zm1UeHVEdEVMTXFZbUtIQU5OWHZrUXBhbzZxblZjQ0c5T0lHSThBZVVWc2FBbkZURUFMd193Y0I.*_gcl_au*NjI2MTU5MDguMTc1MDA2MDUzNw..*_ga*MTYzNTU0NTI3OC4xNzQyMjI2ODg5*_ga_C6V1F2HSMM*czE3NTAzMTkyMzIkbzkzNiRnMSR0MTc1MDMyNTAwMSRqNjAkbDAkaDM3NTg2NTkzNQ..) for migration, the process is partially automated. However, you will still need to perform many migration tasks manually (such as recreating built-in feature configurations, behaviours, fragments, and more). This section outlines what JCMA can migrate automatically and what requires manual intervention.

CAUTION: ScriptRunner Data During JCMA Migrations

When migrating from Jira Data Center to Jira Cloud using the Jira Cloud Migration Assistant (JCMA), ScriptRunner configuration data migrates as part of your Jira data.

According to Atlassian, migration data is [temporarily stored in transit in US-WEST or US-EAST for up to 14 days](https://support.atlassian.com/migration/docs/migrations-trust-and-security-faqs/#Data-management-and-control:~:text=data%20is%20temporarily%20stored%20%27in%2Dtransit%27%20in%20US%2DWEST%20or%20US%2DEAST%20for%20a%20period%20of%20up%20to%2014%20days.) during the migration process. Because ScriptRunner data is embedded within Jira configuration data (for example, [Workflow Rules](../../../cloud/features/workflow-rules.md) are embedded directly into your workflows), it follows the same migration path.

ScriptRunner does not control where Atlassian stores or routes JCMA migration data during transfer.

Our migration processing services operate in both the EU and the US regions. If your ScriptRunner Cloud data residency is set to EU, ScriptRunner migration processing will occur in the EU where applicable. However, any data handled directly by JCMA during migration remains under Atlassian's control.

#### Features supported by JCMA

JCMA automatically migrates the configurations for the following ScriptRunner features:

Warning: These features are copied and then deactivated, with any code commented out.

-   Custom script fields
-   Custom script listeners
-   Custom script scheduled jobs
-   Custom script escalation services
-   Custom workflow functions

#### JQL functions supported by JCMA

If you are using [Enhanced Search](../../../cloud/features/script-runner-enhanced-search.md) JQL functions and Keywords, you must complete an [initial synchronisation](https://docs.adaptavist.com/sr4jc/latest/features/scriptrunner-enhanced-search/scriptrunner-enhanced-search-jql-keywords-synchronization) after migrating so that all functions and keywords work.

JCMA automatically migrates filters containing ScriptRunner JQL functions if equivalent Enhanced Search functions exist. Filters with non-equivalent ScriptRunner JQL functions will be deleted during migration.

The following JQL functions have equivalents in Enhanced Search and are supported by JCMA:

-   addedAfterSprintStart
-   componentMatch
-   dateCompare
-   epicsOf
-   issueFieldExactMatch
-   issueFieldMatch
-   issuesInEpics
-   linkedIssuesOf
-   linkedIssuesOfRecursive
-   linkedIssuesOfRecursiveLimited
-   nextSprint
-   parentsOf
-   previousSprint
-   projectMatch
-   subtasksOf
-   versionMatch

Note: The Enhanced Search version of the dateCompare function requires a valid JQL query in the first parameter. It will be automatically migrated when all parameters are provided. If there's a mismatch between Cloud/DC issue field names (for example in custom fields), the migration won't automatically create an Enhanced Search filter, and it will need to be created manually.

It is important to note that even if equivalent functions exist, filters that contain invalid or unparseable Jira Cloud JQL will not be normalized and may cause errors in Enhanced Search.

For example, a JQL query in Jira Data Center that escapes double quotes using backslashes, such as `issueFunction in issuesInEpics("\"project\" = \"SLASH\""),` is valid in Jira Data Center but can cause issues during migration to Jira Cloud. To avoid problems during migration, we recommend the following:

-   Update these queries prior to migration by replacing escaped double quotes with a Jira Cloud-compatible format (for example, using single quotes where applicable).
-   If the filter owners cannot be migrated, transfer ownership of the filters in your Jira Data Center instance before completing the migration.
-   Ensure that the original filter owner in Jira Cloud is an active user with access to the Jira Cloud instance, as well as to any groups or projects with which the filters are shared.

#### JCMA post migration steps

1.  Check the [migration report](https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud/troubleshoot-scriptrunner-migration#troubleshoot-scriptrunner-migration-migration-reports--en) in ScriptRunner for Jira Cloud to find the details of any problems during filter migration.
    
    All script configurations for other ScriptRunner features (such as built-in feature configurations, behaviours, fragments, etc.) will need to be recreated manually.
    
2.  Review all deactivated custom scripts, update them for Cloud compatibility, and reactivate them.
3.  Manually update ScriptRunner for Jira Cloud as described in the [Manually migrate ScriptRunner](https://docs.adaptavist.com/sr4js/latest/scriptrunner-migration/scriptrunner-migration-to-cloud/migration-checklist#manually-migrate-scriptrunner--en) section.

Tip: Once custom script fields, listeners, or scheduled jobs are migrated, subsequent migrations will not overwrite them. To re-migrate these items, delete them from the Cloud instance before performing another migration.

Note: JCMA Notes

You should note the following points when using [JCMA](https://marketplace.atlassian.com/apps/1222010/jira-cloud-migration-assistant?hosting=datacenter&tab=overview&_gl=1*l8m3e8*_gcl_aw*R0NMLjE3NDQ3MDg1NDIuQ2owS0NRandoX2lfQmhDekFSSXNBTmltZW9FQXlzOUxmdG81Zm1UeHVEdEVMTXFZbUtIQU5OWHZrUXBhbzZxblZjQ0c5T0lHSThBZVVWc2FBbkZURUFMd193Y0I.*_gcl_au*NjI2MTU5MDguMTc1MDA2MDUzNw..*_ga*MTYzNTU0NTI3OC4xNzQyMjI2ODg5*_ga_C6V1F2HSMM*czE3NTAzMTkyMzIkbzkzNiRnMSR0MTc1MDMyNTAwMSRqNjAkbDAkaDM3NTg2NTkzNQ..):

-   If re-migrating a project, delete the project and associated workflows/workflow scheme for workflow rules to be migrated correctly.
-   Built-in script conditions or validators migrated from Jira DC are not supported and will display in ScriptRunner for Jira Cloud as blank validators or conditions. Therefore, once the migration is performed, these will need to be deleted.

## ✅ Test thoroughly

Warning: Make sure all testing is completed in a staging environment.

Perform extensive testing of all migrated components:

-   Projects and issues
-   Workflows
-   Scripts
-   JQL functions
-   ScriptRunner-specific functionalities

Ensure all ScriptRunner functionalities work as expected in the Cloud environment.

## ✅ Train your team

Train your admins on the differences between Jira Data Center and Jira Cloud:

-   Make sure they're familiar with the new ScriptRunner for Jira Cloud interface and capabilities. To get them started, refer your admins to our [ScriptRunner for Jira Cloud training](../../../cloud/uncategorized/t/training.md) documentation.
-   Highlight the differences in [scripting in ScriptRunner for Jira Cloud](../../../cloud/get-started/scripting-in-script-runner-for-jira-cloud.md).

Train the rest of your team on [Enhanced Search](../../../cloud/features/script-runner-enhanced-search.md) so they're familiar with the new functionality.

## ✅ Go live

After thorough testing and team training, you're ready to go live with your migrated ScriptRunner for Jira Cloud instance. Consider the following when you go live:

-   Make sure all users are aware of this move to Cloud.
-   Once live, monitor the performance of your instance and your scripts. Keep an eye out for any unexpected behaviors.
-   Encourage any team members or admins to provide feedback and report any issues.
