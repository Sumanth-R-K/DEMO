<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0F172A,100:075E54&height=160&section=header&text=Patel%20Brothers%20AI%20Assistant&fontSize=38&fontColor=ffffff&desc=Conversational%20Grocery%20Support%20Engine%20%E2%80%A2%20n8n%20%2B%20AI%20Agent&descAlignY=72&descSize=16" width="100%" />

<br />

[![Live Demo](https://img.shields.io/badge/Live_Demo-075E54?style=flat-square&logo=githubpages&logoColor=white)](https://sumanth-r-k.github.io/DEMO/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)](https://n8n.io/)
[![Cloudflare Tunnel](https://img.shields.io/badge/Cloudflare_Tunnel-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/)

</div>

> **Disclaimer:** This is an independent educational prototype. It is **not affiliated with, endorsed by, or an official product of Patel Brothers or WhatsApp**. All store locations, hours, and promotional data are sample records created for demonstration purposes.

---

## Overview

An interactive, WhatsApp-inspired customer support web application backed by an **n8n automation workflow** and an **AI agent**. This project demonstrates how retail grocers can automate high-frequency customer inquiries—such as store locators, operating hours, weekly promotions, and guided ordering—through a familiar chat interface with a decoupled backend architecture.

**Sample prompts to test:**
- `"Hi"`
- `"Where is the nearest Patel Brothers store?"`
- `"What are your store timings?"`
- `"Show me this week's deals."`
- `"I want to place a grocery order."`
- `"Can I speak to a human representative?"`

---

## Preview

<!-- Add screenshots or a GIF of the chat interface here -->

---

## Core Features

| Feature | Description |
| :--- | :--- |
| **WhatsApp-Style UI** | Clean message bubbles, responsive input box, send action, and persistent browser-side session tracking. |
| **AI-Powered Responses** | Customer messages are interpreted by an AI agent driven by a configured language model and system prompt. |
| **n8n Orchestration** | A webhook-based workflow manages incoming requests, routes data, and returns structured JSON replies. |
| **Store Directory** | Provides instant lookup for locations, street addresses, contact details, and operating hours. |
| **Promotions & Deals** | Serves structured weekly deal records in response to promotional queries. |
| **Guided Ordering** | Walks users through a conversational grocery ordering flow. |
| **Human Handoff** | Detects escalation requests when a customer asks to speak with a live representative. |

---

## System Architecture

```mermaid
flowchart LR
    A[Customer] -->|Types message| B[Chat UI<br/>GitHub Pages]
    B -->|POST + session ID| C[Cloudflare Tunnel]
    C --> D[n8n Webhook]
    D --> E[AI Agent]
    E <--> F[(Store & Deals Data)]
    E -->|Generated response| D
    D -->|JSON reply| B
    B -->|Renders message| A
