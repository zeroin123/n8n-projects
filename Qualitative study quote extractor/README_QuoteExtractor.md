# Qualitative Study Quote Extractor

An n8n automation that batch-processes academic PDFs from Google Drive, uses an LLM to extract verbatim participant quotes and key findings related to happiness and wellbeing, and outputs deduplicated results to a Google Sheet.

## How It Works

1. **Scan Google Drive** — The workflow searches a designated Drive folder for PDF files.
2. **Batch Processing** — Each PDF is processed in a loop: downloaded, and its text extracted.
3. **Text Chunking** — A custom code node splits the extracted text into manageable chunks sized for the LLM context window.
4. **LLM Extraction** — Each chunk is sent to **GPT-4o-mini** with a strict system prompt that enforces:
   - Verbatim-only extraction (no paraphrasing or hallucination).
   - Full-sentence context for each quote.
   - Separate JSON objects per distinct speaker or concept.
   - Source metadata (file name, page/section when available).
5. **Deduplication** — A code node parses the LLM output and removes duplicate quotes across chunks.
6. **Output** — Clean, deduplicated results are appended to a Google Sheet for further qualitative analysis.
7. **Rate Limiting** — A wait node is included between iterations to respect API rate limits.

## Tech Stack

| Component | Service / Tool |
|-----------|---------------|
| Automation platform | n8n |
| LLM | OpenAI GPT-4o-mini |
| File source | Google Drive |
| Text extraction | n8n Extract from File node |
| Chunking & dedup | Custom JavaScript (n8n Code nodes) |
| Output | Google Sheets |

## Architecture

```
Google Drive (scan for PDFs)
        │
        ▼
   Loop Over Items
        │
        ▼
  Download PDF → Extract Text → Chunk Text
        │
        ▼
  GPT-4o-mini (extract quotes as JSON)
        │
        ▼
  Parse & Deduplicate
        │
        ▼
  Append to Google Sheet
```

## Setup Notes

- Place the academic PDFs in the target Google Drive folder before running.
- The LLM prompt is tuned for studies on happiness and wellbeing — adjust the system prompt for other research domains.
- OpenAI and Google (Drive + Sheets) credentials must be configured in n8n.
- The workflow uses a manual trigger; activate it on-demand when new papers are ready.
