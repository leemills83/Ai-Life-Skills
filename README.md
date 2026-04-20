# AI Life Skills

A personal collection of skills, plugins, and connectors for [Claude Code](https://claude.ai/code) — built to improve day-to-day life through AI-powered workflows.

## What's in here

This repo contains Claude Code components that extend what Claude can do in everyday contexts: summarising content, managing notes, organising information, and more. Everything is built around apps and services I actually use.

| Component | Type | Description |
|-----------|------|-------------|
| [summarise](./summarise/SKILL.md) | Skill | Converts any source — YouTube, articles, PDFs, books, podcasts — into structured Craft notes with reference documents |

## How to use

### Installing a skill

Copy the skill's `SKILL.md` to your global Claude commands directory to make it available as a `/slash-command` in any Claude Code session:

```bash
cp summarise/SKILL.md ~/.claude/commands/summarise.md
```

Skills can also be used without installing — just open the `SKILL.md` and follow the workflow manually, or share it with Claude as context.

### Requirements

Skills in this collection may require:

- **[Claude Code](https://claude.ai/code)** — the CLI or desktop app
- **MCP connectors** — some skills use app-specific connectors (e.g. Craft). Install these via Claude Code settings.
- **CLI tools** — the summarise skill uses `yt-dlp`, `defuddle`, `pdftotext`, and `pandoc` for content extraction

## Skills

### [Summarise](./summarise/SKILL.md)

Turn any piece of content into a structured Craft note — complete with a tldr callout, section breakdowns, and reference documents for every concept and person mentioned.

**Supports:** YouTube videos · Web articles · PDFs & papers · Books & EPUBs · Podcasts

**Requires:** Craft MCP connector · `yt-dlp` · `defuddle` · `pdftotext` · `pandoc`

**Install:**
```bash
cp summarise/SKILL.md ~/.claude/commands/summarise.md
```

**Usage:**
```
/summarise https://youtu.be/... detailed general
/summarise /path/to/paper.pdf minimal expert
```

## Philosophy

These skills are built for personal use, not mass distribution. They're opinionated about the apps I use (Craft for notes, for example) and the workflows that suit me. The trade-off is simplicity — no configuration layers, no compatibility shims, just direct integrations that work.

If something here is useful to you, feel free to adapt it for your own setup.

## Contributing

This is a personal project, but suggestions and ideas are welcome via issues.
