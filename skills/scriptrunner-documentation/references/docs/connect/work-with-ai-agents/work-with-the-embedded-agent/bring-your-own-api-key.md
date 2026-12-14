# Bring your own API key

- Platform: connect
- Space: SRC
- Hierarchy: Work with AI Agents > Work with the Embedded Agent
- Doc ID: doc-src-507a0ebc-082b-4034-a7d3-f0d2fba9ecf2-3b32b4d234ab1207
- Source: https://docs.adaptavist.com/src/latest/work-with-ai-agents/work-with-the-embedded-agent#bring-your-own-api-key--en

Every task in a team runs with ScriptRunner Connect's API key or one assigned by a Super Admin.

By default, the [embedded agent](../work-with-the-embedded-agent.md) (the AI agent built into the web app) runs on ScriptRunner Connect's own key, within the daily and weekly allowance of your team's plan. A Super Admin can give the team its own Anthropic or OpenAI API key instead. Every task in the team then runs on that key, the provider bills the key's owner for it, and your team sets its own spend limits.

Bring your own API key when:

-   Your team needs to use the agent more than your plan allows.
-   You want to choose which models your team can use, including OpenAI's.
-   Your company has approved a provider and wants the agent's model calls to go through its own account.
-   You want a monthly spend limit for the team and an allowance for each person.

## Key terms

Platform key

ScriptRunner Connect's own key. A team without a key of its own runs on it, within its plan's allowance.

Team API key

An Anthropic or OpenAI API key added by a Super Admin for the team. A team has, at most, one key at a time

Provider

The company the key is from. It runs the models and bills the key's owner.

Monthly spend limit

How much the whole team can spend on its key in a calendar month.

Daily/weekly allowance

How much each person in the team can spend in a day or a week. Each member has the team's default allowance unless they've been given a custom allowance.

Effort

How much the model reasons before it answers. Users pick it under Reasoning in the _Model picker_. More effort usually gives better answers and costs more.

Subagents

Helpers the agent uses for short lookups, such as reading documentation. They can run on a different model from the one the user picked.

Task

A conversation with the embedded agent. A few places in the web app call it a chat.

Note: Amounts are in US dollars. The month starts on the 1st, the day at midnight and the week on Monday, all in UTC.

## Where to find API key info

Click Team settings in the side navigation, then open the AI agent tab. Which tabs you see there depends on your role in the team.

Tabs that appear based on role:

| Tab | Super Admin | Admin | Member |
| --- | --- | --- | --- |
| Settings: the switch that turns the agent on or off, the team API key, and the models and effort | Yes, and can change them | Yes, read-only | Only the switch, read-only |
| Limits: spend limits and allowances | Yes, and can change them | No, only a note that a Super Admin can see them | No |
| Usage: this month's spend and each member's allowance, while the team has a key | Yes, in dollars, and can reset usage | Yes, as percentages | No |
| History: the team's use over a range of days | Yes, with spend in dollars | Yes, with spend as shares | No |

Note: The _[History](https://docs.adaptavist.com/src/latest/work-with-ai-agents/work-with-the-embedded-agent#topic-3573--en__team-history-tab)_ tab shows whether the team has its own API key.

## Before you start

-   You need to be a Super Admin of the team.
-   Create an API key with the provider, in [Anthropic's console](https://platform.claude.com/) or on [OpenAI's API keys page](https://platform.openai.com/api-keys). The provider bills the account the key is associated with.
-   Set a spend limit with the provider too. The amounts ScriptRunner Connect displays are estimates, and the provider's invoice is the final figure.

## Add a team key

1.  On the Settings tab, in the _Team API key_ section, click Add a team key.
2.  Pick the Provider: _Anthropic_ or _OpenAI_.
3.  Paste the key into API key.
4.  Click Add key.

We check the key before it's saved. If the provider refuses the key, the dialog explains why and nothing changes. Once the key is saved, we store it in an encrypted form. It's never displayed again: the page displays only its last four characters, so you can tell keys apart.

Within a minute, every task in the team runs on the key. The first time your team adds a key, it starts with suggested limits: $500 a month for the team, and $20 a day and $60 a week for each person. Change them on the Limits tab. If your team has had a key before, it retains its limits.

Note: A new key can take up to a minute to reach every part of the agent. A task started in that minute may stop, saying the team's key isn't set up. If one does, wait a minute and send the message again.

## Check the key's status

The Team API key section displays the provider, the key's last four characters, who added it and when, and a status:

| Status | What it means | What to do |
| --- | --- | --- |
| _Working_ | Tasks run on the key. | Nothing. |
| _Needs attention_ | Tasks can't run on the key, or one stopped because of it. The line below the key says why. | Follow the line below the key (see the next table). |
| _Status unknown_ | The status couldn't be checked just now. | Reload the page. |

When the status is _Needs attention_, the line below the key says one of these:

| The line says | What to do |
| --- | --- |
| The provider refused the key. | Click Replace key and add a working key. The provider may have revoked or deleted it. |
| The provider account behind the key is out of credit, over its rate limit or at a spend limit set with the provider. | Check the account with the provider: add credit or raise the limit there. |
| The key is no longer set up for the agent. | Click Replace key and add the key again. |
| Tasks on the key are currently unavailable, and replacing it won't help. | Contact support. |

## Replace the key or switch provider

1.  On the Settings tab, click Replace key.
2.  Keep the Provider, or pick the other one.
3.  Paste the new key into API key and click Replace key.

With the same provider, the new key takes over within a minute, and running tasks continue. Replace a key this way when you rotate it, rather than removing it and adding it again.

Note: A replaced key can take up to a minute to reach every part of the agent. Until then, some requests to the model still use the old key, and a task may stop, saying the team's key isn't set up. When you rotate a key, keep the old one active with the provider for a few minutes after replacing it. If a task stops during that minute, resend the message.

Warning: Switching to the other provider stops tasks running on the old key at their next request to the model. Users then pick from the new provider's models. Spend limits and allowances stay as they are. Each provider's model settings are preserved, so switching back restores the ones your team had.

## Remove the key

1.  On the Settings tab, click Remove key.
2.  Confirm with Remove key.

Warning: Removing the key returns the team to the platform key and its plan's allowance. Tasks running on the team's key stop at their next request to the model. Spend limits and allowances are preserved, and the model settings are restored if a key from the same provider is added again. The team's monthly spend then counts from zero.

## Choose models and effort

While the team has a key, the Settings tab has a Models and effort section. It lists the provider's current models, so the choices change as the provider releases new ones.

| Setting | What it does |
| --- | --- |
| Models users can pick | The models the model picker offers. At least one stays ticked. |
| Lowest effort users can pick, Highest effort users can pick | The range of effort the picker offers. |
| Team default model, Team default effort | What a new task starts with. The model is one that users can pick. |
| Subagent model, Subagent effort | What subagents run on. Any of the provider's models, whether or not users can pick it. |

The first key from a provider starts with suggested model settings. Click Save model settings to apply your changes.

Users then see only the models and efforts you allowed. A task on a model you no longer allow moves to the team's default model.

Note: Each model and effort costs a different amount per task. Allowing a cheaper model and making it the default makes the team's limits go further.

## Set spend limits and allowances

Spend limits and allowances apply only while the team runs on its own key. On the platform key, the team's plan sets the limits.

On the Limits tab, under _Team and default limits_:

| Field | What it limits |
| --- | --- |
| Monthly spend limit for the team | Everything the team spends on its key in a calendar month. |
| Daily allowance per user | What each person can spend in a day, unless they have a custom allowance. |
| Weekly allowance per user | What each person can spend in a week, unless they have a custom allowance. |

Enter an amount in dollars, or tick No limit, then click Save limits.

To give someone a different allowance, click Add user under _Custom allowances_. Pick the User, then choose a Daily allowance and a Weekly allowance: _Team default_, _No limit_ or _Amount_. Click Save allowance. To change or drop a custom allowance, click Edit or Remove in the user's row.

## Follow team spending

The Usage tab appears while the team has a key. It displays:

-   The month, headed with its name and reset date, shows what the team has spent against its monthly spend limit.
-   Members: what each member has spent today and this week, against their allowance.

A Super Admin sees dollars, and an Admin sees percentages. All amounts are estimates; the provider's invoice is the final figure.

A Super Admin can forgive spend so far, to let the team or a person carry on before a limit resets:

| Button | What it does |
| --- | --- |
| Reset month | Forgives the team's spend so far this month. Members' allowances don't change. |
| Reset everyone's day, Reset everyone's week | Forgives every member's spend so far today, or this week. |
| A member's Reset menu: Reset daily allowance, Reset weekly allowance | Forgives that member's spend so far today, or this week. |

A reset forgives only the limit it names. Spend forgiven from a day still counts toward the person's week and the team's month, and spend forgiven from a week still counts toward today's allowance and the team's month.

On the [_History_](https://docs.adaptavist.com/src/latest/work-with-ai-agents/work-with-the-embedded-agent#topic-3573--en__team-history-tab) tab, rows for the team's key also display Estimated spend for a Super Admin, or Share of the team key's spend for an Admin. Rows for the platform key display _N/A_.

## What your team sees

While the team runs on its own key:

-   The [_Model picker_](https://docs.adaptavist.com/src/latest/work-with-ai-agents/work-with-the-embedded-agent#topic-3573--en__embedded-agent-choose-a-model) lists only the models and efforts a Super Admin allowed.
-   The usage summary at the top of the model picker and under _[Agent usage](https://docs.adaptavist.com/src/latest/work-with-ai-agents/work-with-the-embedded-agent#topic-3573--en__embedded-agent-usage-allowance)_ in the menu under your name, displays your own Daily allowance and Weekly allowance, and the Team monthly limit.
-   A warning appears in the agent panel when one of the limits is nearly used up. It suggests a cheaper model or less effort, if one exists.
-   When a limit is reached, the user can't send new messages until it resets:

| The panel says | What happened | Who can help |
| --- | --- | --- |
| _Allowance used_: You have used today's AI agent allowance. | The person's daily allowance is used up. | A Super Admin: raise the allowance or reset the day. |
| _Allowance used_: You have used this week's AI agent allowance. | The person's weekly allowance is used up. | A Super Admin: raise the allowance or reset the week. |
| _Monthly limit reached_: Your team has used its monthly AI agent spend limit. | The team's monthly spend limit is reached. | A Super Admin: raise the limit or reset the month. |
| The provider refused your team's API key, so the run stopped. | The provider no longer accepts the key. | A Super Admin: replace the key. |
| Your team's provider account is out of credit, over its rate limit or at a spend limit set with the provider, so the run stopped. | The provider's account has run out of room. | A Super Admin: check the account with the provider. |
| _Team API key missing_ | The key is no longer set up. | A Super Admin: add the key again. |

On the platform key, a Super Admin also sees a link to AI agent settings in the usage warning and when the team's allowance is used up, to add a team key.

## Billing and data

-   The provider bills you.
    -   Every task on the team's key is billed by the provider to the key's owner. The amounts ScriptRunner Connect displays are estimates.
-   Model calls go to your provider.
    -   The agent sends its requests to the provider of your key under your agreement with them. They are not bound to your [ScriptRunner Connect region](https://docs.adaptavist.com/src/latest/security#security-measures--en). Read [Anthropic's commercial terms](https://www.anthropic.com/legal/commercial-terms) or the [OpenAI Services Agreement](https://openai.com/policies/business-terms/) for what they do with your data. We do not train AI models on your data.
-   Your tasks stay where they were.
    -   Tasks and attached files are still stored in your ScriptRunner Connect region.
-   Changes are audited.
    -   Adding, replacing, or removing the key, and changing the models, limits, allowances, or usage, are recorded in the team's [audit log](../../observability/audit-logs.md); for example _Agent team API key set_, and _Agent spend limits changed_.

## Best practices

-   Use a key for ScriptRunner Connect only, and set a spend limit with the provider so you can track its spend and stop it in one place.
-   Start with the suggested limits, then raise them once you understand how the team uses the agent.
-   Give heavier users a custom allowance instead of raising everyone's.
-   Allow a cheaper model and make it the default. Users can still choose a more capable one for more demanding work.
-   Keep subagents on a cheaper model. Their lookups rarely need the most capable one.
-   Rotate a key with Replace key, not by removing it and adding it again, which restarts the team's monthly spend and stops tasks from running.

## Limits

| Limit | Value |
| --- | --- |
| A spend limit or allowance | Up to $1,000,000, with at most two decimals, or no limit |
| History | The last 6 months |
