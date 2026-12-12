# MedBrief — AI Medical Document Summarization

**Project 6:** Medical Document Summarization (Team Project — Borg El Arab Technological University, Health Informatics IT)

## Overview
**MedBrief** is an educational AI-powered healthcare prototype that converts long clinical notes, discharge summaries, and medical PDF documents into structured, easy-to-read summaries while keeping the **original medical text side-by-side** for accuracy verification.

## Features
- **Mobile Summarizer Flow (3 Connected Steps):** Upload a medical PDF/TXT file (extracted client-side via PDF.js) or paste/load sample clinical notes, generate a structured AI summary, and copy it with one click.
- **Structured AI Output:** Categorizes medical text into **Condition**, **Findings**, **Medicines**, **Follow-up**, and **Key Points**.
- **Side-by-Side Grounding Check:** Displays the original medical text directly next to the AI summary to verify no facts are missed or hallucinated.
- **Web Dashboard:** Manage saved sample documents, view metrics, and inspect side-by-side summaries.
- **Bilingual Support (EN / AR):** Instant English and Arabic interface toggle.
- **PWA Ready:** Installable on mobile and desktop browsers (`manifest.json`, `sw.js`, `icon.svg`).

## Responsible AI & Data Privacy
- Uses **synthetic, anonymized sample data only**. Never upload real patient records.

## How to Run
1. Open `index.html` directly in any modern browser, or
2. Host via **GitHub Pages** (`Settings -> Pages -> Deploy from main branch / root`).
