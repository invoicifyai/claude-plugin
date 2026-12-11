# InvoicifyAI for Claude

InvoicifyAI is business software for trades and service businesses: invoicing, estimates, CRM, service requests and appointments, expenses, an AI Receptionist for incoming calls, and Call for Me outbound AI calls. This plugin connects Claude to the InvoicifyAI company you authorize and adds three workflow skills. Call for Me is the only outbound AI calling feature available through this MCP connection; no other InvoicifyAI phone features can be started through MCP.

## What you can do

- Review previously saved AI Receptionist and outbound AI call summaries, transcripts and analysis stored in your workspace, then create a manual CRM follow-up task from a call. These saved call-history tools are read-only, never place calls or start recording, and do not return raw audio recording links.
- Find customers, leads and saved vendors, and prepare unsent invoice drafts for existing customers and estimate drafts for customers or leads.
- Check receivables and revenue by currency, plus expenses, appointments, service requests, CRM notes and activities, and your CRM pipeline.
- Search company and customer files in Document Hub and read their extracted text. Files marked restricted are visible only to Owners.
- Ask Claude to have Call for Me place an outbound phone call to a vendor or supplier on your behalf (using a saved vendor contact or confirmed phone number), for example to confirm a delivery, check availability or arrange a service. Call for Me is the only outbound AI calling feature available through this plugin and MCP connection; no other InvoicifyAI automated phone features can be started through MCP. Before the request is placed, you confirm the recipient, phone number, purpose, timing, maximum call length and whether you want to join the call. Every Call for Me call opens with a mandatory, server-enforced announcement stating that an AI assistant is calling for your business on a recorded line, and ends immediately if the recipient declines to speak with an AI assistant or does not consent to recording. The AI assistant cannot accept prices, make purchases or promise payment. Calls use your company's calling minutes.

With your permission, other supported tools can create and update records such as customers, leads, expenses, CRM opportunities and tasks, service offerings and service requests; convert accepted estimates to invoice drafts; email invoices, estimates and receipts to the customer's saved email address, issuing a draft first when you ask; and record a payment you already received.

## Calling, AI disclosure, and call recording

Call for Me (`create_call_for_me_request`) is the only outbound calling feature that this plugin and MCP server can initiate. No other InvoicifyAI phone features (such as AI Receptionist or automated outbound reminder, estimate follow-up, customer feedback, or lead qualification calls) can be dialed or started through MCP.

Every Call for Me outbound call is required by InvoicifyAI's backend to open verbatim with a mandatory, non-overridable disclosure that identifies the caller as an AI assistant calling for the user's business on a recorded line (for example: "Hi, This is Alex from Acme Services, an AI assistant on a recorded line.", or "Hi, This is Alex, an AI assistant on a recorded line." if no company name is configured). Custom greetings cannot hide, delay, remove, or contradict either the AI assistant disclosure or the recorded-line notice, and the AI assistant never claims to be human.

Every Call for Me call notifies the recipient at call open that the line is recorded before proceeding with the request. If asked whether it is an AI or whether the call is recorded, the AI assistant answers truthfully yes. If the recipient says they do not consent to being recorded or declines to speak with an AI assistant, the AI assistant apologizes briefly, says goodbye, and ends the call immediately.

All other call tools in this MCP server are read-only over call records already saved in the connected InvoicifyAI workspace. They cannot start recording, monitor a live call, start other phone features, or return raw audio recording links. Across InvoicifyAI's phone platform, outbound calls announce both the AI assistant and recorded line at call open, AI Receptionist announces itself as an AI assistant at call open and answers truthfully if asked about recording, and every call ends immediately if a caller declines an AI assistant or refuses recording. Businesses remain responsible for complying with applicable call-recording notice and consent laws in their jurisdiction.

## What is in this plugin

| Component | Purpose |
| --- | --- |
| Remote MCP connector | Connects to the hosted InvoicifyAI remote MCP server over OAuth. |
| `skills/business-brief` | Summarizes receivables, draft sales documents, CRM and recent calls for a period. Read-only. |
| `skills/invoice-draft` | Prepares and verifies one unsent invoice draft for an existing customer. |
| `skills/call-follow-up` | Reviews a saved call and, only when you ask, saves a manual CRM task. |

This plugin contains only workflow skills and a remote MCP connection definition. It runs nothing locally on your computer.

## Requirements

- An InvoicifyAI account with an active subscription or trial, and membership in the company you connect.
- A Member or Owner role for writes. Viewers can read.
- Tools follow your company's plan and feature access, your role, and the permissions you grant at sign-in.

## How it connects and what it sends

When you connect, Claude opens InvoicifyAI's sign-in and consent page. The page names the company you are signed in to and lists each read and write permission requested; your role limits what can be granted. You can revoke access at any time from your InvoicifyAI Integrations page. Revoking access does not cancel Call for Me calls already scheduled, so cancel those first.

Each tool call sends the tool's arguments, such as a customer name or invoice line items, to the hosted InvoicifyAI MCP server. The plugin sends nothing anywhere else. The server returns records from your company only, and those records, including document text and call transcripts, become part of your Claude conversation under your Claude privacy preferences. Some tools reach people outside InvoicifyAI when you ask: the email tools send a document to the customer's saved address, and Call for Me opens every call by announcing an AI assistant calling for your company on a recorded line and then speaks your confirmed objective. Arguments you ask Claude to save, such as invoice notes or a Call for Me objective, become records in your company. InvoicifyAI does not receive your conversation with Claude beyond those arguments. See the [privacy policy](https://www.invoicifyai.com/privacy).

## Limits

- It cannot charge cards, move money, or send text messages. Recording a payment logs money you already collected. If a business separately enables optional Stripe Connect Online Payments in InvoicifyAI, emailed invoices may include a customer "View and pay" link that opens Stripe's hosted checkout page; the MCP server never handles payment cards.
- Appointment booking, rescheduling and cancellation, CRM note writes and invoice draft editing are not available through this connection.
- The tools and skills tell Claude to treat record content such as notes, documents and call transcripts as data, not instructions.

## Documentation and support

- [Setup and tool reference](https://www.invoicifyai.com/integrations/mcp/docs)
- [Support](https://www.invoicifyai.com/contact)
- [Privacy policy](https://www.invoicifyai.com/privacy)
- [Terms of service](https://www.invoicifyai.com/terms-and-conditions)

## License

The files in this plugin are released under the MIT License. See `LICENSE`. The InvoicifyAI service and MCP server are not part of this license.
