# Free WhatsApp MCP server, on Meta's official API

**Free for 100 contacts, with no time limit. Connect the number of your WhatsApp Business app and [keep the app on your phone](https://app.messagingme.fr/en/whatsapp-coexistence/).** Your AI works on the same number: ChatGPT, Claude, Cursor or any other.

One address to add: `https://api.messagingme.app/mcp`. Nothing to install, no key to create. Your AI connects your number, writes and sends messages, builds an AI agent that answers your customers, and reads your figures.

It runs on the official WhatsApp API. Meta charges its messages separately. This page is maintained by [Messaging Me](https://app.messagingme.fr/en/whatsapp-mcp/), which hosts the server.

## Connect your AI in three steps

1. **Add the connector.** In your AI, add a custom connector (MCP) with this address: `https://api.messagingme.app/mcp`
2. **Authorize it.** A page opens in your browser: sign in with Google, your email address or a password. No account yet? Your workspace is created right there, for free.
3. **Say "Connect my WhatsApp number".** Your AI gives you a link, you open it and follow Meta's window.

To check, without changing anything, ask: "Where does my workspace stand?"

## Where to paste the address

| Your AI | Where |
|---|---|
| **Claude** (web, desktop, mobile) | Connectors page, **+ Add**, **Add custom connector**. Every plan accepts it: the free one keeps a single custom connector, and in a team, an owner adds it. [Claude's guide](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp) |
| **ChatGPT** (web) | **Plugins**, **+**, **Add custom MCP server**, then call it with `@` in the conversation. OpenAI opens it depending on your plan and your workspace's rules. [OpenAI's guide](https://help.openai.com/en/articles/12584461) |
| **Claude Code** | The [plugin](https://github.com/messagingme/messagingme-plugin), which also guides you step by step, or the command below |
| **Codex** | The same [plugin](https://github.com/messagingme/messagingme-plugin), or the command below |
| **Cursor** | `.cursor/mcp.json`, with the block below |
| **Another AI** | Its settings, wherever it accepts a remote MCP server with OAuth |

Claude Code:

```bash
claude mcp add --transport http messagingme https://api.messagingme.app/mcp
```

Then type `/mcp`, choose `messagingme`, and authenticate.

Codex:

```bash
codex mcp add messagingme --url https://api.messagingme.app/mcp
codex mcp login messagingme
```

Cursor:

```json
{
  "mcpServers": {
    "messagingme": { "url": "https://api.messagingme.app/mcp" }
  }
}
```

## What you can ask

On the Free plan:

- "Connect my WhatsApp number."
- "Write an order confirmation template and submit it to Meta."
- "Send the appointment reminder to this customer."
- "Build an AI agent that answers from my website, and test it with me."
- "Who wrote to us today and is still waiting for a reply?"
- "Connect my Shopify store and send a message when an order ships."

From the Solo plan, also:

- "When a customer writes 'appointment', ask for their city, call my API to offer three slots, and hand over to the team if they hesitate."
- "Prepare a campaign for the customers who bought last month."

Every tool, with what it does: [documentation](https://console.messagingme.app/developers/mcp.en.md).

## What your AI cannot do alone

- **Send a template or launch a campaign.** It prepares the message, the audience and the cost. Nothing leaves before an administrator clicks, on the page it links to.
- **Write freely after 24 hours.** Beyond 24 hours without a message from the customer, WhatsApp only accepts a template approved by Meta.
- **Write to someone who said STOP.** The message is refused.

## What it costs

| Plan | Price | Contacts | What it adds |
|---|---|---|---|
| Free | €0, no time limit | 100 | The MCP server, the API, one AI agent, 1,000 templates a month, for one user |
| Solo | €15 a month | 250 | The console, conversation scenarios and campaigns, for one user |
| Pro | €49 a month | 1,000 | A team of 3, a phone number included, unlimited sends |

People who write to you count as contacts. Meta charges its messages separately, and the AI agent uses prepaid credit. [All plans](https://app.messagingme.fr/en/pricing/).

## Is this the right WhatsApp MCP server for you?

- **You run a business and want your AI to work with your customers on WhatsApp**: yes, it is made for that.
- **You want an AI to read your personal WhatsApp chats**: no. This server only opens a business number connected to the official API. The servers that read a personal account go through WhatsApp Web with a QR code, which WhatsApp's terms do not allow, and the number can be suspended.
- **You develop your own integration directly with Meta**: look at Meta's own MCP server first, made to manage and debug a WhatsApp Business integration.
- **You have more than 100 contacts and a budget of zero**: compare the [official free plans](https://github.com/messagingme/free-whatsapp-api), some count messages instead of contacts.

## More

- [MCP server documentation](https://console.messagingme.app/developers/mcp.en.md)
- [API quickstart](https://console.messagingme.app/developers/api/quickstart.en.md) and [TypeScript SDK](https://github.com/messagingme/messagingme-sdk)
- [Keep the WhatsApp Business app on your phone](https://app.messagingme.fr/en/whatsapp-coexistence/)
- In French: [app.messagingme.fr/mcp-whatsapp](https://app.messagingme.fr/mcp-whatsapp/). In Portuguese: [app.messagingme.fr/pt/mcp-whatsapp](https://app.messagingme.fr/pt/mcp-whatsapp/)

A question, or an AI where the address does not work? Open an issue.
