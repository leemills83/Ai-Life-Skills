---
name: summarise
description: Summarise any source (YouTube, article, PDF, book, podcast) into richly formatted Craft notes with interconnected reference documents. Usage: /summarise url-or-path [detailed|minimal] [general|expert|high school]
---

# Summarise Skill

## Overview
The Summarise skill converts any source—YouTube videos, articles, whitepapers, podcasts, books—into richly formatted Craft notes with interconnected reference documents. All notes are stored in Craft using the Craft MCP connector.

## Core Architecture

**Craft folder structure** (created automatically on first run):
- `Summaries/` — summary notes, organised by content type
- `Summaries/References/` — concept, company, and product notes
- `Summaries/People/` — person biographies
- `Summaries/Transcripts/` — preserved audio/video transcripts
- `Summaries/Log/` — session activity logs

**CLI dependencies:** yt-dlp, defuddle, pdftotext, pandoc, optional mlx_whisper or ElevenLabs API

**Craft MCP tools used:**
- `folders_list`, `folders_create` — ensure folder structure exists
- `documents_create`, `documents_list`, `document_search` — create and locate notes
- `markdown_add` — write formatted content into documents
- `blocks_update` — append to existing log documents

## Workflow Stages

**Step 0 — Bootstrap:** Call `folders_list` to check whether the `Summaries/` hierarchy exists. For any missing folder, call `folders_create`. Confirm CLI tools are available for the required content type.

**Step 0.5 — Depth selection:** User chooses detailed (comprehensive reference notes, highest-tier model) or minimal (summarise only, Sonnet, reference creation skipped).

**Step 1 — Text extraction:** Content type detection triggers the appropriate tool—auto-captions for YouTube, defuddle for web articles, pdftotext for PDFs, pandoc for EPUBs/DOCx.

**Step 1b — Transcript preservation:** Audio/video content generates a timestamped transcript document in `Summaries/Transcripts/`. The summary document links to it by name.

**Step 2 — Output structure:** Document location and metadata determined by content type (see Content Type table below). Use `document_search` before creating a document to avoid duplicates.

**Step 3 — Depth analysis:** Word count drives section count and summary length (1:5 to 1:10 ratio). Sources exceeding 3,000 words trigger parallel subagent dispatch, one per section. Long sources are split into sections and summarised in parallel.

**Step 4 — Assembly:** Summary written with `markdown_add` using the structure below. Concepts and people are referenced in **bold**; dedicated Craft documents are created for each in Step 5.

**Step 5 — Reference completion:** In detailed mode, for every bolded concept, company, product, and person: call `document_search` to check whether a note already exists. Create missing notes with `documents_create` + `markdown_add` in `Summaries/References/` or `Summaries/People/`. Zero unresolved references enforced in detailed mode.

**Step 6 — Session log:** Call `document_search` to find today's log document in `Summaries/Log/`. If it exists, append with `blocks_update`; if not, create it with `documents_create` + `markdown_add`. Log entry includes: content title, source URL, reference terms created, people documented.

## Summarise Document Format

```markdown
> [!tldr]
> One-paragraph overview of the source's core argument or content.

## Section Title
Body text with **bolded concepts**, **bolded people**, and **bolded organisations** wherever they first appear. Subsequent mentions plain text.

## Section Title
...

## People Mentioned
- **Person Name** — role or relevance
- ...
```

**Formatting rules:**
- No `# Title` heading — the document title in Craft serves this purpose
- Metadata (source URL, date, tags, author) goes in the document's first `markdown_add` block as a blockquote, not repeated in body
- Each section proportional to source length; book chapters receive 300–600 words each

## Craft Document Metadata Block

Every summarised document opens with this block before the tldr callout:

```markdown
> **Source:** <URL or file path>
> **Type:** youtube | article | paper | book | podcast | lecture
> **Author/Channel:** <name>
> **Date:** <YYYY-MM-DD>
> **Depth:** detailed | minimal
```

## Critical Requirements

- **Bold references:** Every concept, person, place, company, product, and title is **bolded** on first mention; a corresponding Craft document is created in detailed mode
- **No duplicate documents:** Always run `document_search` before creating a note; update the existing document if found
- **No title headings in body:** Document title in Craft is the heading; body starts with the metadata block
- **Book depth:** Each chapter receives a 300–600 word dedicated section, not batched summaries
- **Model hierarchy:** Detailed mode uses Opus (if available) or Sonnet; minimal uses Sonnet; Haiku never invoked
- **Transcript linking:** Transcript document name included in the summary metadata block under `> **Transcript:**`

## Audience Adaptation

Language complexity matches requested reader level:
- **High school/college:** plain language with inline jargon explanations on first bold reference
- **General:** balanced technical detail
- **Expert:** technical terminology prioritised; focus on novel contributions

## Content Type Handling

| Type | Extraction | Craft Location | Tag |
|------|-----------|----------------|-----|
| YouTube | yt-dlp auto-subs or Whisper | `Summaries/<Channel>/` | youtube |
| Article | defuddle parse | `Summaries/` | article |
| PDF/Paper | pdftotext | `Summaries/` | paper |
| Book/EPUB | pandoc markdown extraction | `Summaries/` | book |
| Podcast | Whisper transcription | `Summaries/<Show>/` | podcast |

Subfolders for YouTube channels and podcast shows are created with `folders_create` on first encounter.

## Model Assignment Strategy

- **Parallel subagents** (highest available model) dispatch for sources exceeding 3,000 words—one per section, or batches of 20–25 for reference note creation
- **Minimal mode** caps at Sonnet; detailed mode escalates to Opus when accessible
- **Never Haiku** across any workflow stage
