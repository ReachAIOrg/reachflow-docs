# Give the AI seller or ChatGPT a task

[Русский](../ru/agents.md) · English · [Қазақша](../kk/agents.md) · [Español](../es/agents.md) · [O‘zbekcha](../uz/agents.md)

For a task inside ReachFlow, open AI seller and start a new conversation. Name the account, describe the result and set boundaries on actions. Answer follow-up questions in the same thread. Check the recipient, message and sending account before approving a send.

## Connect an external assistant

1. In the intended workspace, open Connections → ReachFlow MCP and select the setup option. Ask the owner if it's unavailable.
2. When the ChatGPT OAuth option is available, use the address from the card and choose OAuth in your compatible client's settings. Confirm the workspace and review permissions.
3. For an initial check, use read-only access to the relevant sections. Keep passwords, login codes and access keys out of messages.
4. Ask the assistant which workspace it's connected to and what it can do. Compare its answer with ReachFlow. Available actions depend on permissions and client support.

Choosing who replies to customers is a separate setting. In Settings, the owner can check the default reply source and any per-segment overrides. An external agent needs to be able to pick up reply tasks. Leave the existing settings in place if you're only checking access.

## Sample requests

**Check product facts**

> Summarize the offer from our saved knowledge. Separate confirmed terms from missing details. Give one example of a question for a manager. Don't change anything.

**Review a reply**

> Read the latest exchange in the selected dialog on the work account. Compare it with the product terms and prepare one draft. Stop if someone has already replied. Don't send anything.

**Check the budget**

> Check available credits and holds. Estimate one search for ten contacts, ten first messages and twenty replies. Only report the cost. Don't start work or pay for anything.

**Export a conversation**

> If permitted, prepare a text archive of the selected conversation without attachments. Tell me when it's ready. Don't forward it.

Only export conversations you're authorized to retain. The download link is for the owner, expires and works once.

## Check completion

Open search history for a search, Dialogs for a message and [transaction history](billing.md) for spending. If a task is still running, check its status before trying again to avoid duplicate charges. An estimate in chat does not confirm payment.

[All guides](README.md) · [Sign in](https://reachflow.tech/login)
