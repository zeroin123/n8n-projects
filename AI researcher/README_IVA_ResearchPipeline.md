# IVA – AI Research Pipeline

An n8n automation that takes a research topic from a user, searches the web for relevant sources, generates a structured HTML report, and puts it through a human-in-the-loop review cycle via email before delivering the final PDF.

## How It Works

1. **Topic Submission** — A user fills out a web form specifying a research topic, subtopics, and a brief description.
2. **Web Research** — The workflow uses **Tavily** to search the web for sources relevant to the submitted topic and subtopics.
3. **Report Generation** — **GPT-4o** analyzes the search results for relevance and generates a structured HTML report with a title, introduction, subtopic sections, bullet points, and references.
4. **Human Review (email loop)** — The initial report is emailed to the user for review. The user can either approve or send back feedback with revision requests.
5. **Revision** — If the reviewer disapproves, a second GPT-4o call revises the report based on the feedback and resubmits it for another round of review.
6. **Final Delivery** — Once approved, the HTML report is converted to PDF, uploaded to Google Drive, shared with the user, and logged in a Google Sheet for record-keeping. A confirmation email with the shared link is sent to the requester.

## Tech Stack

| Component | Service / Tool |
|-----------|---------------|
| Automation platform | n8n |
| LLM | OpenAI GPT-4o |
| Web search | Tavily |
| PDF conversion | HTML/CSS-to-PDF node |
| File storage | Google Drive |
| Logging | Google Sheets |
| Communication | Gmail (human-in-the-loop review) |

## Architecture

```
Web Form (topic, subtopics, description)
        │
        ▼
   Tavily Search
        │
        ▼
  GPT-4o (generate HTML report)
        │
        ▼
  Email report to reviewer ◄──────┐
        │                         │
    ┌───┴───┐                     │
    ▼       ▼                     │
 Approve  Disapprove              │
    │       │                     │
    │       ▼                     │
    │   GPT-4o (revise report) ───┘
    ▼
 Convert to PDF → Upload to Drive → Share → Email confirmation
                                         → Log in Sheets
```

## Setup Notes

- Tavily and OpenAI API keys must be configured in n8n.
- Gmail OAuth is required for the review loop and final delivery emails.
- Google Drive and Sheets OAuth are needed for storage and logging.
