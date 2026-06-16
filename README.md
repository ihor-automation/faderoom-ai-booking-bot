# FadeRoom — AI Booking Assistant for Telegram

An AI chatbot that handles customer questions and books appointments for a small business — answering FAQs, capturing leads, and saving every booking straight into Google Sheets, automatically and 24/7.

Built as an end-to-end automation with **n8n + OpenAI**. This is a demo project modeled on a typical barbershop ("FadeRoom"), built to show a complete, working AI booking flow.

## Demo

<!-- HOW TO ADD VISUALS:
     While editing this README on github.com, drag your demo video (mp4) and your
     screenshots directly into the editor here. GitHub uploads each file and inserts
     its link automatically — you never type a URL.
     Replace the two placeholder lines below by dragging your images onto them,
     or delete a line if you don't have that screenshot. -->

https://github.com/user-attachments/assets/e763bfca-b9f3-400b-b9fb-cb5b5a1b2925

<img width="1348" height="992" alt="Снимок экрана 2026-06-16 122144" src="https://github.com/user-attachments/assets/5f2f1253-a1dc-4933-af15-04845741f0d4" />

<img width="1527" height="681" alt="Снимок экрана 2026-06-16 122548" src="https://github.com/user-attachments/assets/6c3591e0-c720-45dc-80bd-14b156e00575" />


## The problem

Small businesses lose customers to the same repetitive messages all day — *"How much?"*, *"What time do you open?"*, *"Can I book Thursday?"*. Many arrive after hours, when no one replies. This bot answers instantly, around the clock, and turns those chats into booked appointments captured in one place.

## What it does

- **Answers FAQs** about services, prices, hours, and location — in the customer's own language.
- **Remembers the conversation** — it keeps context between messages and never re-asks what was already said.
- **Validates bookings** — rejects past dates, times outside opening hours, and dates more than 30 days ahead.
- **Captures the booking** — collects name, service, and preferred time, then writes the lead straight into a Google Sheet (a simple CRM).
- **Works 24/7** on Telegram (the same logic extends to WhatsApp).

## How it works

n8n is the orchestrator. Telegram and OpenAI never talk to each other directly — every message flows through n8n.

```
Customer (Telegram)
      |  message
      v
   n8n  (AI Agent)
      |-- OpenAI (gpt-4o-mini)  — understands & replies
      |-- Memory               — keeps conversation context per user
      \-- save_booking tool     — appends the lead to Google Sheets
      |
      v  reply
Customer (Telegram)
```

The AI Agent runs on a system prompt containing the business's info (services, prices, hours, booking rules), a conversation memory keyed to each user, and a Google Sheets tool it calls once it has collected a valid booking.

## Tech stack

- **n8n** — workflow automation / orchestration
- **OpenAI (gpt-4o-mini)** — language understanding & replies
- **Telegram Bot API** — the messaging channel
- **Google Sheets** — lead / booking storage (CRM)
- Pattern: **AI Agent + memory + tool-calling**

## Run it yourself

1. Import `faderoom-workflow.json` into your n8n instance.
2. Add credentials: a **Telegram bot token**, an **OpenAI API key**, and a **Google Sheets service account** (share your target sheet with the service-account email).
3. Create a Google Sheet with these columns: `Timestamp`, `Name`, `Service`, `Preferred time`, `Telegram user`.
4. For a local n8n, expose the webhook with a tunnel (e.g. cloudflared), then publish the workflow.

> Credentials are **not** included in the workflow file — you add your own.

## What I'd build for production

This is a focused MVP. For a real, paying client I would add:

- **Live availability** — integrate a real calendar (Google Calendar / Calendly) instead of only capturing requests.
- **Capacity & staff** — bookings per barber, double-booking prevention, per-staff working hours.
- **Days off & holidays** — block closed days dynamically, not just Sundays.
- **A real database** — Postgres / Airtable instead of Sheets, with persistent conversation memory.
- **A proper knowledge base (RAG)** — so the bot answers from larger, changing content.
- **WhatsApp** channel and an always-on hosted deployment.

## Built by Ihor

I build custom AI chatbots & automations for small businesses.

- Fiverr: [My Fiverr gig](https://www.fiverr.com/s/akr8Qpa)
- GitHub: [github.com/ihor-automation](https://github.com/ihor-automation)
