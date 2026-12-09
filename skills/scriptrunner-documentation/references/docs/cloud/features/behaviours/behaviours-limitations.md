# Behaviours Limitations

- Platform: cloud
- Space: SR4JC
- Hierarchy: Features > Behaviours
- Doc ID: doc-sr4jc-72b17a77-a09b-483b-947a-a0516635e997-7a48df4c926903b5
- Source: https://docs.adaptavist.com/sr4jc/latest/features/behaviours#behaviours-limitations--en

Note: As more capabilities become available in the UI Modifications API, more functionality can be built in ScriptRunner's Behaviours feature. We are actively enhancing this feature by integrating new capabilities as Atlassian releases them.

Atlassian created an API called [UI Modifications](https://developer.atlassian.com/platform/forge/custom-ui-jira-bridge/uiModifications/) on the Forge platform, which made it possible for ScriptRunner to build Behaviours.

ScriptRunner for Jira Cloud Behaviours relies upon Atlassian's UI Modifications REST API. We register UI Modifications for each ScriptRunner Behaviour; however, there are certain limitations set by Atlassian, including:

-   The number of UI Modifications (Behaviours) an app can register:
    
    Currently, this limit is set at 3000.
    
-   The number of contexts each UI Modification can have:
    
    This limit is set at 1000. By context, we mean space x work type x view.
    
-   The number of characters in each Behaviour script:
    
    ScriptRunner can store up to 50,000 characters in scripts associated with a Behaviour. This includes the sum of all characters in all scripts in a single behaviour after compiling from TypeScript to JavaScript, plus our metadata. For more information, see the data in the POST request in [Atlassian's documentation](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-ui-modifications--apps-/#api-rest-api-3-uimodifications-post).
    

You can find further information in [Atlassian's UI Modifications](https://developer.atlassian.com/platform/forge/apis-reference/jira-api-bridge/uiModifications/#uimodifications) guide and [Jira Cloud platform REST API](https://developer.atlassian.com/cloud/jira/platform/rest/v3/api-group-ui-modifications--apps-/#api-rest-api-3-uimodifications-post).

Some other points worth noting about Behaviour scripts:

-   The language used when writing the logic for Behaviour scripts is JavaScript and not Groovy. You can refer to our [scripting](../../get-started/scripting-in-script-runner-for-jira-cloud.md) information for more details.
-   Complex scripts may affect the speed at which your Behaviours run and may be slower than simple or efficient scripts.
-   You can apply Behaviours to the Create, Issue, and Transition views (Create, View/Edit, Transition view types) of a Jira work item. For details, refer to [Behaviours Supported Fields and Products](https://docs.adaptavist.com/sr4jc/latest/features/behaviours/behaviours-supported-fields-and-products).
-   Behaviours may be applied to certain supported fields only. Not all fields are currently supported in all available views. Refer to our [documentation](https://docs.adaptavist.com/sr4jc/latest/features/behaviours/behaviours-supported-fields-and-products) to discover which fields are supported on each supported view.
-   Both company-managed and team-managed Jira spaces support Behaviours; however, business spaces (a subset of team-managed or JWM spaces) support the Global Issue Create (GIC) or Create view type only. Refer to [Behaviours Supported Fields and Products](https://docs.adaptavist.com/sr4jc/latest/features/behaviours/behaviours-supported-fields-and-products) for details.
-   In Behaviours, some Jira-native system fields can be custom field types. An example of this is the Labels field, which is a Jira-native system field. Only Jira-native system fields are supported, so your Behaviours may not function correctly if you have created a custom field of _type_ Labels.

Additional considerations for Behaviour scripts and Forms:

-   Behaviours is built on Atlassian's [UI Modifications API](https://developer.atlassian.com/platform/forge/understanding-ui-modifications/). UI Modifications works with Jira fields as they are rendered on a [supported view](https://docs.adaptavist.com/sr4jc/latest/features/behaviours/behaviours-supported-fields-and-products). When you move a field into a Form, the portal stops rendering the Jira field and Forms renders its own question instead. As a result, there is no UI Modifications field for `getFieldById()` to bind to, so the call silently fails.
    
-   Linking a Form field to an existing Jira custom field does not change this behavior. The link only maps the answer to the Jira field when the form is submitted; it does not restore the Jira field to the portal screen. Refer to [Atlassian's documentation](https://support.atlassian.com/jira-service-management-cloud/docs/what-are-form-fields-and-jira-fields/) for more information.
    
-   If you want to:
    
    -   Set, hide, or validate a field live on the portal create view, then keep the field on the request form, not inside a Form.
        
    -   Read or write form answers from a script, at any time, then use the [Forms REST API](https://developer.atlassian.com/cloud/forms/rest/).
        

## Related content

-   If you are migrating from DC/Server to Cloud, take a look at our [Feature Parity and Script Alternatives](../../script-runner-migration-to-cloud/feature-parity-and-script-alternatives.md).
