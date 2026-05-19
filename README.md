# local-ai-editor

A fully local, self-hosted visual web editor. Open any local React/Next.js/Vite project, see it live in a canvas, click elements to inspect them, and chat with an AI agent that edits your source files directly.

Zero cloud dependencies. Works with any OpenAI-compatible LLM endpoint.

## Stack

- **Editor UI**: Next.js 15 (App Router)
- **Agent**: Mastra with native filesystem + shell tools
- **Database**: SQLite via Drizzle ORM
- **Styling**: Tailwind + shadcn/ui

## Structure

```
apps/
  editor/       ← Next.js app
packages/       ← shared packages (Phase 4+)
```

## Getting started

```bash
bun install
cp apps/editor/.env.example apps/editor/.env.local
bun dev
```
