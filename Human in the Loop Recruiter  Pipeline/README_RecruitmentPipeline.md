# AI Recruitment Pipeline – CV Reviewer & Interview Scheduler

An n8n automation that monitors a Google Drive folder for new CVs, evaluates each candidate using an AI agent, and either schedules an interview or sends a polite rejection email — fully hands-off.

## How It Works

The project consists of two connected workflows:

### 1. CV Reviewer
- A **Google Drive Trigger** watches a designated folder for newly uploaded CV files.
- Files are downloaded and text is extracted automatically.
- An **AI Agent** (Mistral) analyzes the CV content against the requirements for an *Entry-Level Data Analyst* position and returns a structured assessment including the candidate's name, email, and a suitability recommendation.
- A conditional branch then routes the candidate:
  - **Eligible** → The workflow calls the Interview Scheduler sub-workflow and moves the CV to a "reviewed" folder.
  - **Not eligible** → A second AI Agent drafts and sends a professional rejection email via Gmail, and the CV is moved to the reviewed folder.

### 2. Interview Scheduler (sub-workflow)
- Receives the candidate's full name and email from the CV Reviewer.
- An **AI Agent** (Mistral) fetches all existing Google Calendar events for the following work week (Mon–Fri, 08:00–18:00).
- It identifies the earliest available 1-hour slot that doesn't conflict with existing events.
- A calendar event is created with the candidate and recruiter as attendees.
- The agent returns a JSON confirmation with the scheduled time and attendee list.

## Tech Stack

| Component | Service / Tool |
|-----------|---------------|
| Automation platform | n8n |
| LLM | Mistral (via Mistral Cloud) |
| File storage & trigger | Google Drive |
| Calendar | Google Calendar |
| Email | Gmail |
| Output parsing | n8n Structured Output Parser |

## Architecture

```
Google Drive (new CV uploaded)
        │
        ▼
  Download & Extract Text
        │
        ▼
   AI Agent (evaluate CV)
        │
    ┌───┴───┐
    ▼       ▼
 Eligible  Not Eligible
    │       │
    ▼       ▼
 Schedule   AI Agent (draft rejection)
 Interview       │
    │            ▼
    ▼         Gmail (send rejection)
 AI Agent
 (find free slot → create event)
    │
    ▼
 Google Calendar
```

## Setup Notes

- Place candidate CVs in the monitored Google Drive folder to trigger the pipeline.
- The job role and evaluation criteria are defined in the CV Reviewer agent prompt — edit to match your open position.
- Google Calendar, Drive, and Gmail OAuth credentials must be configured in n8n.
- The Interview Scheduler is invoked as a sub-workflow and can also be reused independently.
