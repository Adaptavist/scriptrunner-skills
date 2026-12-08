# Rovo Integration

- Platform: confluence-cloud
- Space: SR4CC
- Hierarchy: Features > AI and Agents
- Doc ID: doc-sr4cc-e0ffa8e4-36c0-4645-93a5-51a31ffc285b-a0f80306019f94ad
- Source: https://docs.adaptavist.com/sr4cc/latest/features/ai-and-agents/rovo-integration

Learn how to use Atlassian Rovo within ScriptRunner for Confluence Cloud to write scripts, answer ScriptRunner questions, and improve your Confluence automations.

Warning: Rovo is turned on by default.

Rovo is Atlassian's AI offering that helps you search, chat, and use agents to accelerate tasks across all your connected SaaS apps. Learn more about [Rovo](https://www.atlassian.com/software/rovo/guides/end-user-guide/what-is-rovo) from Atlassian. Rovo has been integrated into ScriptRunner for Confluence Cloud to help you write scripts, answer questions about ScriptRunner, and improve your Confluence automations.

You can open Rovo from within ScriptRunner for Confluence Cloud in two ways:

-   Select Ask Agent on any ScriptRunner screen:
-   Select the Agent button on any code editor, and then select Open Agent:
    
    Note: You can also select Explain this script or Use script as context here when there is a script in the editor. Learn more in a [following section](https://docs.adaptavist.com/sr4cc/latest/features/ai-and-agents/rovo-integration#concept-shlt4hk9--en__section-64).
    

After selecting Open Agent, Rovo appears on the right-hand side of the screen. There, you can chat with Rovo. You can:

-   Ask questions about ScriptRunner for Confluence Cloud
    
-   Create, update, or delete listeners, script jobs, CQL script jobs, custom macros, and Script Manager files.
    

Rovo in ScriptRunner for Confluence Cloud aligns with existing permissions. Using Rovo to create or change listeners, jobs, macros and Script Manager files needs a Confluence admin. Using Rovo to run scripts use your own permissions by default, but you can ask for a script to run as the ScriptRunner app instead.

Rovo changes go live immediately, but they do not appear in the ScriptRunner audit log yet.

Warning: Rovo answers use AI. Make sure to verify your results before implementing them in your production instance.

## Example actions and questions for Rovo

You can ask Rovo to help you manage your instance and implement new automations, like:

-   Create a custom macro that shows a page status and the related approvers
-   Create a scheduled job that adds a label to any page that hasn't been viewed in 3 months and was created by a now deactivated user
-   Create a script that creates a custom Space setup
-   Is there a place in this script to use HAPI? (Make sure to include a script in the question.)

Learn more about [how to prompt Rovo](https://www.atlassian.com/software/rovo/guides/end-user-guide/prompt-fundamentals) from Atlassian.

## Use Rovo on a specific script

When you select the agent button on a code editor, you can select two options for help with a script that is populated in the editor: Explain this script and Use script as context

After selecting Explain this script, Rovo opens on the right-hand side of your screen and runs an analysis of the script. When it finishes, it sends a detailed report of what the script is and how it works. For example, you can receive a summary of the script, Inputs (like APIs and URLs), Confluence Effects (like Permanent Deletion and Logging), Control Flow (like iteration and completion), and Risks and Considerations (like permissions and performance warnings). You also get example follow-up prompts you can send the agent.

After selecting Use script as context, Rovo opens on the right-hand side of your screen with the script loaded, waiting for further instructions. You receive follow-up prompts you can send the agent to get started.

## Restricting the Rovo agent

Atlassian currently gives administrators limited controls over app agents, and there's no way to remove one from a site. We have submitted feedback to Atlassian asking for better controls.

In the meantime, you can restrict the agent to specific people in Rovo Studio. Follow these steps:

1.  Open Rovo Studio.
    
2.  Select Agents in the left sidebar.
    
3.  Find the ScriptRunner for Confluence agent, and then select Edit Agent.
    
4.  Under Users and Collaborators, select Add people, and then add one user.
    
    Tip: We recommend setting this to an administrator.
    
5.  Turn off Open to all users under User Access.
    

## Use a different AI agent

If you want to use your own agent, please refer to [Connect AI Agents to ScriptRunner for Confluence Cloud with MCP](connect-ai-agents-to-script-runner-for-confluence-cloud-with-mcp.md).
