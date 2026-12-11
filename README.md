# InvoicifyAI for Claude

InvoicifyAI is business software for trades and service businesses: invoicing, estimates, CRM, service requests and appointments, expenses, an AI Receptionist for incoming calls, and Call for Me outbound AI calls. This plugin connects Claude to the InvoicifyAI company you authorize and adds three skills that show Claude how to use it well. Call for Me is the only AI calling agent that can be triggered through this MCP connection; no other InvoicifyAI AI voice agents can be initiated through MCP.

## What you can do

- Review previously saved AI Receptionist and outbound AI call summaries, transcripts and analysis stored in your workspace, then create a manual CRM follow-up task from a call. These call-history tools are read-only, never initiate calls or start recording, and do not return raw audio recording URLs.
- Find customers, leads and saved vendors, and prepare unsent invoice drafts for existing customers and estimate drafts for customers or leads.
- Check receivables and revenue by currency, plus expenses, appointments, service requests, CRM notes and activities, and your CRM pipeline.
- Search company and customer files in Document Hub and read their extracted text. Files marked restricted are visible only to Owners.
- Ask Claude to have Call for Me place an outbound phone call to a vendor or supplier on your behalf (using a saved vendor contact or confirmed phone number), for example to confirm a delivery, check availability or arrange a service. Call for Me is the only AI calling agent available through this plugin and MCP connection; no other InvoicifyAI AI voice agents can be started through MCP. Before the request is placed, you confirm the recipient, phone number, purpose, timing, maximum call length and whether you want to join the call. Every Call for Me call opens with a mandatory, server-enforced announcement stating that an AI assistant is calling for your business on a recorded line, and ends immediately if the recipient declines to speak with an AI or does not consent to recording. The AI agent cannot accept prices, make purchases or promise payment. Calls use your company's calling minutes.

With your permission, other supported tools can create and update records such as customers, leads, expenses, CRM opportunities and tasks, service offerings and service requests; convert accepted estimates to invoice drafts; email invoices, estimates and receipts to the customer's saved email address, issuing a draft first when you ask; and record a payment you already received.

## Calling, AI disclosure, and call recording

Call for Me (`create_call_for_me_request`) is the only calling agent that this plugin and MCP server can initiate. No other InvoicifyAI phone agents (such as AI Receptionist or automated outbound reminder, estimate follow-up, customer feedback, or lead qualification agents) can be dialed or started through MCP.

Every Call for Me outbound call is required by InvoicifyAI's backend to open verbatim with a mandatory, non-overridable disclosure that identifies the caller as an AI assistant calling for the user's business on a recorded line (for example: "Hi, This is Alex from Acme Services, an AI assistant on a recorded line.", or "Hi, This is Alex, an AI assistant on a recorded line." if no company name is configured). Tenant greeting customizations cannot hide, delay, remove, or contradict either the AI assistant disclosure or the recorded-line notice, and the agent never claims to be human.

Every Call for Me call notifies the recipient at call open that the line is recorded before proceeding with the request. If asked whether it is an AI or whether the call is recorded, the agent answers truthfully yes. If the recipient says they do not consent to being recorded or declines to speak with an AI assistant, the agent apologizes briefly, says goodbye, and ends the call immediately.

All other call tools in this MCP server (`list_agent_calls`, `get_agent_call`, `get_agent_call_transcript`, `get_agent_call_analysis`, and `get_agent_call_analytics`) are read-only over call records already saved in the connected InvoicifyAI workspace. They cannot start recording, observe a live call, launch other AI agents, or return raw audio recording URLs. Across InvoicifyAI's telephony platform, outbound phone agents announce both the AI assistant and recorded line at call open, AI Receptionist announces itself as an AI assistant at call open and answers truthfully if asked about recording, and all phone agents end the call immediately if a caller declines an AI or refuses recording. Businesses remain responsible for complying with applicable call-recording notice and consent laws in their jurisdiction.

## What is in this plugin

| Component | Purpose |
| --- | --- |
| `.mcp.json` | Connects to the InvoicifyAI MCP server at `https://mcp.invoicifyai.com/mcp`. |
| `skills/business-brief` | Summarizes receivables, draft sales documents, CRM and recent calls for a period. Read-only. |
| `skills/invoice-draft` | Prepares and verifies one unsent invoice draft for an existing customer. |
| `skills/call-follow-up` | Reviews a saved call and, only when you ask, saves a manual CRM task. |

The plugin contains no code, hooks, commands, local servers or scripts. It runs nothing on your computer.

## Requirements

- An InvoicifyAI account with an active subscription or trial, and membership in the company you connect.
- A Member or Owner role for writes. Viewers can read.
- Tools follow your company's plan and feature access, your role, and the permissions you grant at sign-in.

## How it connects and what it sends

When you connect, Claude opens InvoicifyAI's sign-in and consent page at `app.invoicifyai.com`. The page names the company you are signed in to and lists each read and write permission requested; your role limits what can be granted. You can revoke access at any time in InvoicifyAI under Settings, Integrations. Revoking access does not cancel Call for Me calls already scheduled, so cancel those first.

Each tool call sends the tool's arguments, such as a customer name or invoice line items, to `https://mcp.invoicifyai.com/mcp`. The plugin sends nothing anywhere else. The server returns records from your company only, and those records, including document text and call transcripts, become part of your Claude conversation under your Claude data settings. Some tools reach people outside InvoicifyAI when you ask: the email tools send a document to the customer's saved address, and Call for Me opens every call by announcing an AI assistant calling for your company on a recorded line and then speaks your confirmed objective. Arguments you ask Claude to save, such as invoice notes or a Call for Me objective, become records in your company. InvoicifyAI does not receive your conversation with Claude beyond those arguments. See the [privacy policy](https://www.invoicifyai.com/privacy).

## Limits

- It cannot charge cards, move money, or send text messages. Recording a payment logs money you already collected. If a business separately enables optional Stripe Connect Online Payments in InvoicifyAI, emailed invoices may include a customer "View and pay" link that opens Stripe's hosted checkout page; the MCP server never handles payment cards.
- Appointment booking, rescheduling and cancellation, CRM note writes and invoice draft editing are not available through this connection.
- The tools and skills tell Claude to treat record content such as notes, documents and call transcripts as data, not instructions.

## Documentation and support

- Setup and tool reference: <https://www.invoicifyai.com/integrations/mcp/docs>
- Support: <https://www.invoicifyai.com/contact> or support@invoicifyai.com
- Terms: <https://www.invoicifyai.com/terms-and-conditions>

## License

The files in this plugin are released under the MIT License. See `LICENSE`. The InvoicifyAI service and MCP server are not part of this license.
