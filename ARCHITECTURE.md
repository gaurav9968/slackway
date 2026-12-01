# Architecture

A high-level overview of Slackway. Source code, API details and infrastructure details are private.

## Components

| Component | Role |
|---|---|
| Web app | Provides the inbox, contacts, automations, wallet, projects and settings |
| API | Connects the web app to stored data and other services |
| Incoming message handler | Receives WhatsApp messages, updates contacts and saves messages |
| Automation engine | Compares text messages with active keyword rules |
| Storage | Uses MySQL for business data and files for message history |

## How an incoming message works

```mermaid
sequenceDiagram
  participant C as Customer
  participant W as WhatsApp Cloud API
  participant S as Slackway
  participant U as Business user
  C->>W: Sends a message
  W->>S: Delivers the message
  S->>S: Finds the connected WhatsApp number
  S->>S: Updates the contact and saves the message
  opt A text message matches a rule
    S->>S: Sends a reply or calls a webhook
  end
  U->>S: Inbox checks for new messages
  S-->>U: Shows the message
```

## How automations work

| Condition | When it matches |
|---|---|
| Contains | The text appears anywhere in the message |
| Equals | The whole message matches the text |
| Starts with | The message begins with the text |

Matching ignores upper and lower case for standard English letters. Each rule can send a message or call a webhook. If a message matches more than one rule, each matching rule can run.

## From quotation to payment

```mermaid
flowchart LR
  A[Open a chat] --> B[Fill in the quotation]
  B --> C[Create the PDF<br/>in the browser]
  C --> D[Send it in the chat]
  D --> E[Create a Razorpay<br/>payment link]
  E --> F[Share the link<br/>in the chat]
  F --> G[See the payment status]
```

Quotations and payment links are separate features, so either can be used without the other.

## Design decisions

**Sales tasks stay near the chat.** Users can open quotations, payment links, notes and tags from a conversation.

**People choose AI replies.** A suggestion is placed in the message box and is not sent automatically. Keyword automations are separate and can send replies automatically.

**The inbox checks for updates.** Regular checks work on standard PHP hosting without a separate real-time server.

**Keyword rules are simple.** Users can see which words start an automation and what it will do.

---

© 2026 Gaurav Bansal / Slackroid. All rights reserved. See [LICENSE](LICENSE).
