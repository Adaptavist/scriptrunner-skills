# FAQ for Forge and Native Jira Search Migration

- Platform: cloud
- Space: SR4JC
- Hierarchy: Features > ScriptRunner Enhanced Search > Native Jira Search Update
- Doc ID: doc-sr4jc-a3705f6e-32da-4c30-83a5-06b0a796626e-c1e6277fea22c7d3
- Source: https://docs.adaptavist.com/sr4jc/latest/features/scriptrunner-enhanced-search#native-jira-search-update--en#scriptrunner_enhanced_search_native_jira_search_update--en

This FAQ explains Enhanced Search's move from Connect to Forge and the upcoming move to native Jira search, what it means for your filters, and what (if anything) you need to do.

There are two big updates when it comes to Enhanced Search. We want to do a better job of explaining what each one means for you and your filters.

1.  Move to Forge Remote: DONE. Enhanced Search no longer uses Connect. Your filters keep working when Connect support ends, and you don't need to do anything.
2.  Move to native Jira search: Coming. Date not known yet. Enhanced Search functions will work in Jira's own search bar, and the app will be fully on Forge. We'll convert your filters for you and let you know before anything changes.

The first update is already done, and your filters will keep working when Atlassian ends Connect support in January. Most of this FAQ explains the second update, the move to native Jira search, since that's the one still coming.

## Connect support ending and the move to Forge

Atlassian's admin hub says Connect apps lose support after 2026. Does that affect Enhanced Search?

No. Enhanced Search moved off Connect in November 2026 and now runs on Forge Remote. The Connect end-of-support date doesn't affect it.

Will my filters stop working in January?

No. Your filters, and the boards, dashboards and subscriptions that use them, keep working.

Do I need to do anything?

No. There's nothing to install, approve or change, and you won't lose access to Enhanced Search.

## The move to native Jira search

What is native Jira search?

Enhanced Search functions will work directly in Jira's own search bar, and your filters become regular Jira filters.

When is it happening?

We don't have a date yet. Our native Jira search release depends on Atlassian resolving underlying platform bugs first, and we're continuing to work with Atlassian on them. That means the timing could still shift, and we don't want to give you a date that moves. We'll share one as soon as we're confident in it.

How will I know when it's coming?

We'll email you and show a banner in the app before anything changes.

Do I need to update my filters before the move?

No. We'll convert your filters for you, and any filter that doesn't convert keeps working. You'll have time after the release to update those filters and move them over.

Why did the filter warnings and the analyzer go away?

We removed them because we expect the fix for the 1,000-result limit to ship with native Jira search. You don't need to do anything, and your filters should keep working.

Atlassian have also increased the 25 second function processing limit to 55 seconds. We will highlight any of your functions that exceed this limit when we start transferring filters to native Jira.

What happens to boards, dashboards and subscriptions?

Once a filter is converted, anything that uses it points to the new native Jira filter.

What if a filter doesn't convert?

It stays in the Enhanced Search app and keeps working as it does today, outside native Jira search. We'll flag it as needing attention and give you guidance on what to change. After release, the filter owner or a Jira admin can update it and move it over from the app. We won't keep retrying it automatically.

Can I try native Jira search early?

Yes. Raise a support ticket to join the Early Access Program. Early access works on sandbox and staging sites only, not production, and some features are still missing.

Why do Enhanced Search functions show up in Jira's search but return no results?

Jira suggests the native Jira functions to all customers, as we currently cannot disable the autocomplete suggestions. However, they will only return results for sites enrolled in the Early Access Program. To avoid breaking Jira boards, the functions fail silently rather than throwing an error. Please do not use them in native Jira search unless early access is enabled for your site.
