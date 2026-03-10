# Document Extractor

A general purpose document extraction tool. Upload any PDF and the system uses Claude (Anthropic) to pull structured data from it. Extracted fields are presented for human review before being confirmed and saved.

---

## What It Does

- Accepts PDF uploads via a web interface
- Extracts raw text from the PDF using pdfplumber
- Sends the extracted text to Claude with a defined set of fields to extract
- Returns extracted data in a structured format
- Presents results for human review and confirmation
- Saves confirmed extractions to storage

---

## Why I Built This

This is the foundation product in my Topping Analytics portfolio. It was built deliberately as a learning vehicle to get comfortable with the full development cycle — GitHub, CI/CD, Docker, and production Python — while also producing something genuinely useful.

It is also the core engine that powers the [Contract Intelligence Platform](https://github.com/jack-topping/contract-intelligence). The PDF processing, LLM extraction, and human-in-the-loop review pattern proven here is the same pattern used in that product, with persistence, monitoring, and semantic search layered on top.

---

## Design Principles

**Configurable extraction** — the fields you want extracted are defined at runtime. You tell the system what to look for and it finds it. This makes the tool applicable to any document type across any industry without code changes.

**Human in the loop** — extracted data is always presented for review before being saved. The system surfaces what it found; a human confirms it. This is intentional and reflects how production AI systems should behave.

**Single responsibility** — this tool does one job and does it well. It has no memory of previous documents, no library, and no monitoring layer. Each extraction is independent. That scope is deliberate.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | FastAPI (Python) |
| Frontend | React |
| LLM | Claude (Anthropic API) |
| PDF Processing | pdfplumber |
| Storage | Local file storage (PostgreSQL planned) |
| Containerisation | Docker |
| Deployment | Railway (configured) |
| CI/CD | GitHub Actions |

---

## Architecture Overview

```
PDF Upload (React)
      ↓
FastAPI Backend
      ↓
pdfplumber → Raw Text Extraction
      ↓
Claude API → Structured Field Extraction
      ↓
Human Review Interface (React)
      ↓
Confirmed Extraction → Storage
```

---

## Project Status

Fully built and running locally. Configured for deployment on Railway with a CI/CD pipeline via GitHub Actions.

PostgreSQL integration for confirmed extractions is planned as the next iteration.

---

## Repository

The source code for this project is kept private for client confidentiality reasons. This README documents the project for portfolio purposes.

For questions or a walkthrough, feel free to reach out via [LinkedIn](https://www.linkedin.com/in/jacktopping) or [jacktopping56@gmail.com](mailto:jacktopping56@gmail.com).
