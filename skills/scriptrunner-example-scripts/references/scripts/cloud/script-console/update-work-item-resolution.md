# Update Work Item Resolution

- Platform: cloud
- Feature: script-console
- Tags: issue, hapi, fields, automate
- Language: groovy
- Doc ID: example-cloud-update-issue-resolution-cloud
- Source: https://examples.scriptrunner.io/scripts/update-issue-resolution-cloud

## Overview

Update the resolution of a work item when it transitions between workflows.

## Good to Know

This script can be used in various contexts where you need to update the resolution of a work item.
It is useful for scripting tasks in Jira where you need to dynamically update the resolution when moving tickets through different workflow stages, such as when closing tasks, handling work item duplication, or marking them as completed.

The transition must have a screen with the Resolution field on it. Jira only accepts fields that are on the transition screen, so without one the transition fails with an HTTP 400 error.

## Description

#### Overview
Update the resolution of a work item when it transitions between workflows. 

#### Good to know
This script can be used in various contexts where you need to update the resolution of a work item.
It is useful for scripting tasks in Jira where you need to dynamically update the resolution when moving tickets through different workflow stages, such as when closing tasks, handling work item duplication, or marking them as completed.

The transition must have a screen with the Resolution field on it. Jira only accepts fields that are on the transition screen, so without one the transition fails with an HTTP 400 error.

## Script

```groovy
WorkItems.getByKey("WORK_ITEM_KEY").transition('Done') {
    // Can set any resolutions used in your version of Jira
    setResolution('Duplicate')
}
```

