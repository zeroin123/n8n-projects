# PanicApp – WhatsApp Emergency Response System

An n8n automation that enables registered users to trigger emergency response requests via WhatsApp. The system looks up the sender's details, identifies the responsible local authority for their area, and automatically dispatches an emergency email — all in seconds.

## How It Works

The project consists of two linked workflows:

### 1. User Registration
- A web form collects user details: name, email, sub-city, house number, and WhatsApp number.
- Submissions are appended to a Google Sheets contact registry for future lookups.

### 2. Emergency Dispatch (PanicApp)
- A **WhatsApp Trigger** listens for incoming messages.
- The sender's WhatsApp ID is matched against the contact registry in Google Sheets to retrieve their profile (name, address, phone).
- An **AI Agent** (Mistral) uses a second Google Sheet ("BlockLookUp") as a tool to resolve the sender's sub-city to the appropriate local authority email address.
- The agent composes and sends an **emergency response email via Gmail** containing the user's full name, address, and WhatsApp number.
- A **buffer memory** module maintains conversation context per WhatsApp number.

## Tech Stack

| Component | Service / Tool |
|-----------|---------------|
| Automation platform | n8n |
| LLM | Mistral (via Mistral Cloud) |
| Messaging trigger | WhatsApp Business API |
| Data store | Google Sheets |
| Email dispatch | Gmail |
| Memory | n8n Buffer Window Memory |

## Architecture

```
User (WhatsApp) ──▶ WhatsApp Trigger
                         │
                         ▼
                  Google Sheets (contact lookup)
                         │
                         ▼
                     AI Agent (Mistral)
                    /             \
       Google Sheets              Gmail
      (block lookup)         (send emergency email)
```

## Setup Notes

- Register users through the hosted n8n form before they can use the WhatsApp trigger.
- The **BlockLookUp** sheet must map each sub-city / block name to a responsible authority's email address.
- WhatsApp Business API credentials and Gmail OAuth must be configured in n8n.
