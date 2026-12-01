<div align="center">

<img src="screenshots/banner.jpg" alt="Slackway: WhatsApp chats, sales and payments together" width="100%">

# Slackway

**A web app for managing WhatsApp Business chats, quotations and payment links**

[![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud%20API-25D366?logo=whatsapp&logoColor=white)](#tech-stack)
[![Backend](https://img.shields.io/badge/API-PHP%208%20%2B%20MySQL-777BB4?logo=php&logoColor=white)](#tech-stack)
[![Frontend](https://img.shields.io/badge/frontend-JavaScript-F7DF1E?logo=javascript&logoColor=black)](#tech-stack)
[![Payments](https://img.shields.io/badge/payments-Razorpay-0C2451?logo=razorpay&logoColor=white)](#tech-stack)
[![License](https://img.shields.io/badge/license-proprietary-lightgrey)](LICENSE)

[Slackroid](https://slackroid.com) · [Architecture](ARCHITECTURE.md)

</div>

> **About this repository:** Slackway is a private, commercial project and its source code is proprietary.
> This is a portfolio showcase with a product overview, architecture notes and screenshots.
> **It contains no source code and is not open source.**

---

## The problem

Many small businesses sell through WhatsApp. They chat in one app, make quotations in another and create payment links somewhere else. It can be hard to keep track of which customers still need a reply.

## The solution

Slackway brings these tasks into one web app, using the official WhatsApp Cloud API. A business can reply to customers, send a PDF quotation and share a payment link from the same chat.

## Features

| Area | Features |
|---|---|
| Inbox | Text and media messages, search, filters for unread and recent chats, and a solved status |
| Contacts | Saved contacts, tags, notes and blocking |
| Automations | Keyword rules that send a reply or call a webhook |
| Reply suggestions | Short AI suggestions based on the chat |
| Customer mood | A simple guide based on positive and negative words in customer messages |
| Quotations | A five-step form that creates a PDF to send in the chat |
| Payments | Razorpay payment links and payment status |
| Wallet | Balance, Razorpay top-ups and top-up history |
| WhatsApp accounts | Connection through Facebook, number details and business profile editing |
| Projects | Separate projects for different businesses |

AI suggestions need an OpenRouter or OpenAI key in the project's settings. Choosing a suggestion adds it to the message box, so it can be edited before sending. The mood guide uses a word list, not AI, and may be wrong.

## Screenshots

### Inbox

<img src="screenshots/inbox.jpg" alt="Inbox with a chat, reply suggestions, tags and notes" width="860">

### Automations and quotations

<table>
<tr>
<td><img src="screenshots/automations.jpg" alt="Automation builder with a keyword rule" width="420"></td>
<td><img src="screenshots/quotation.jpg" alt="Five-step quotation form" width="420"></td>
</tr>
</table>

### Contacts

<img src="screenshots/contacts.jpg" alt="Contacts page" width="640">

These screenshots show Slackway's interface in December 2026. **All names, phone numbers, messages, suggestions, rules and figures are demo data.** No customer data was used.

## Architecture

```mermaid
flowchart LR
  C[Customer on WhatsApp] <--> WA[WhatsApp Cloud API]
  WA -->|incoming messages| API[Slackway API<br/>PHP 8]
  API -->|replies| WA
  T[Business user] <--> APP[Web app]
  APP <--> API
  API --> DB[(MySQL and<br/>message storage)]
  API --> AU[Keyword automations]
  API <--> AI[OpenRouter<br/>or OpenAI]
  API <--> RZ[Razorpay]
```

Read more in **[ARCHITECTURE.md](ARCHITECTURE.md)**.

## Engineering highlights

- **Uses the official API.** Messages are sent and received through the WhatsApp Cloud API.
- **Connects within the app.** A business can start connecting its WhatsApp account using Facebook's sign-in window.
- **New messages appear automatically.** The inbox checks for updates and keeps track of message IDs, so old messages are not treated as new.
- **Solved chats can reopen.** A new customer message clears the chat's solved status.
- **Automations can connect to other systems.** A rule can match words in a message, then send a reply or call a webhook.
- **PDFs are made in the browser.** The app creates the quotation PDF on the user's device before it is uploaded and sent.
- **Two AI options.** Reply suggestions can use OpenRouter or OpenAI.

## Tech stack

| Layer | Technologies |
|---|---|
| Web app | HTML, CSS, JavaScript |
| Backend | PHP 8, MySQL, file-based message storage |
| Messaging | WhatsApp Cloud API, Facebook JavaScript SDK |
| AI | OpenRouter, OpenAI |
| Payments | Razorpay |
| PDF | jsPDF, html2canvas |

## About

Built by **Gaurav Bansal**, founder of [Slackroid](https://slackroid.com), Delhi, India.

[Portfolio](https://gauravbansal.slackroid.com/) · [GitHub](https://github.com/gaurav9968)

Related projects: [Updeshad](https://github.com/gaurav9968/updeshad) · [Slackroid Web](https://github.com/gaurav9968/slackroid-web) · [Slackroid Tools](https://github.com/gaurav9968/slackroid-tools) · [NumStock](https://github.com/gaurav9968/numstock) · [SlackPass](https://github.com/gaurav9968/slackpass) · [Slackroid Marketplace](https://github.com/gaurav9968/slackroid-marketplace)

## License

© 2026 Gaurav Bansal / Slackroid. **All rights reserved.** Published for portfolio and evaluation purposes only. See [LICENSE](LICENSE).

Slackway is an independent product. It is not affiliated with or endorsed by Meta, WhatsApp or the other services named here. Third-party names and logos belong to their owners.
