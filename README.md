<div align="center">

# Patel Brothers AI Assistant

**A decoupled, WhatsApp-style conversational support prototype powered by n8n and an AI Agent.**

![HTML5](https://img.shields.io/badge/HTML5-18181B?style=flat&logo=html5&logoColor=E34F26)
![JavaScript](https://img.shields.io/badge/JavaScript-18181B?style=flat&logo=javascript&logoColor=F7DF1E)
![n8n](https://img.shields.io/badge/n8n-18181B?style=flat&logo=n8n&logoColor=EA4B71)
![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare_Tunnel-18181B?style=flat&logo=cloudflare&logoColor=F38020)

[Overview](#overview) • [Architecture](#architecture) • [Setup Guide](#setup-guide) • [Testing](#testing) • [Roadmap](#roadmap)

</div>

> [!NOTE]
> **Disclaimer:** This is an independent educational prototype. It is **not affiliated with, endorsed by, or an official product of Patel Brothers or WhatsApp**. All store locations, hours, and promotional data are sample records created for demonstration purposes.

---

### Overview

This project explores how a retail grocer can automate repetitive customer support inquiries through a familiar chat interface without locking the frontend to a specific AI model. By separating the browser-based UI from an **n8n webhook workflow**, the backend logic, prompts, or data sources can be swapped out at any time with zero frontend rebuilds.

**Example queries supported by the prototype:**
> `"Hi"` · `"Where is the nearest Patel Brothers store?"` · `"What are your store timings?"` · `"Show me this week's deals."` · `"I want to place a grocery order."` · `"Can I speak to a human representative?"`

---

### Capabilities

- **Conversational Chat UI:** Responsive WhatsApp-inspired message bubbles, input controls, and browser-side session persistence.
- **n8n Webhook Orchestration:** Receives incoming `POST` requests with session context and returns structured JSON responses.
- **AI Agent Integration:** Interprets user intent using a configured LLM, system prompt, and structured store/deal records.
- **Multi-Intent Support:** Covers store directory lookups, operating hours, weekly promotions, guided grocery ordering, and human handoff escalation.

---

### Architecture

```mermaid
flowchart TB
    A[Customer] --> B[Web Chat UI<br/>index.html]
    B -->|POST + Session ID| C[Cloudflare Tunnel]
    C --> D[n8n Webhook]
    D --> E[AI Agent]
    E <--> F[(Store & Deals Data)]
    E --> D
    D -->|JSON Reply| B
    B --> A
