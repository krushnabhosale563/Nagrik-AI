# NagrikAI — Citizen Infrastructure Intelligence Platform

> AI-powered Digital Public Good that turns citizen voice into explainable
> infrastructure priorities for policymakers.

**NagrikAI** lets citizens report development needs in Hindi, Marathi, or
English. The AI pipeline detects language, translates, classifies the
category (health, roads, water, power, education), and scores severity.
Reports are clustered by village, and each area gets a transparent
**Priority Score** so planners can see where demand is concentrated and
_exactly why_ a project should receive attention.

---

## What you can do

- **Report an issue** (`Report Issue` tab) — type a complaint in your own
  words. Watch the AI extract language, translation, category, severity,
  and sentiment live as you type, then submit.
- **View the dashboard** (`Dashboard` tab) — a ranked list of priority
  areas, each with a score, the four contributing factors, the recommended
  intervention, and the underlying citizen reports.
- **Understand "why"** — click any area to see its Priority Score broken
  down into request density, average severity, population affected, and
  infrastructure gap — all visible, not a black box.

---

## How the Priority Score works

```
Score = 0.30 × requestDensity
      + 0.25 × avgSeverity
      + 0.20 × populationAffected
      + 0.25 × infrastructureGap
```

Each factor is normalized to 0–100. The formula is deliberately simple and
visible so a policymaker can explain the ranking to anyone. The AI
**supports** the decision — it does not automate public spending.

---

## Architecture

```
Citizen (text/voice) ──▶ AI Pipeline ──▶ Clustering ──▶ Priority Engine ──▶ Dashboard
  Hindi/Marathi/EN        language          by village      explainable       for
                          detection         + category       score             policymakers
                          translation
                          categorization
                          severity
```

| Layer | Tech |
|-------|------|
| Frontend | React + Vite + Tailwind CSS + Lucide icons |
| Backend | Supabase (PostgreSQL) — villages + requests tables |
| AI | Rule-based pipeline (offline) → Gemini edge function (production) |
| Maps/data | Maharashtra village sample dataset |

### AI pipeline

The demo runs a deterministic rule-based pipeline
(`src/lib/aiPipeline.ts`) so it works offline with consistent results. A
Gemini-backed Supabase Edge Function (`supabase/functions/analyze/`) is
deployed and used automatically if a `GEMINI_API_KEY` secret is configured;
otherwise the frontend falls back to the local pipeline. The structured
output contract (`ExtractedInsight`) is identical either way.

### Priority engine

`src/lib/priorityEngine.ts` clusters requests by village, computes the
four-factor score, and generates the "why is this prioritized" evidence
and the recommended intervention per area.

---

## Project structure

```
src/
  App.tsx                  — shell + navigation
  lib/
    types.ts               — shared TypeScript types
    supabase.ts            — Supabase client + queries
    aiPipeline.ts          — language/translation/category/severity + Gemini contract
    priorityEngine.ts      — clustering + explainable scoring
    uiMeta.ts              — category/severity/language display metadata
  views/
    Dashboard.tsx          — policymaker dashboard (ranking + detail panel)
    Report.tsx             — citizen report form with live AI preview
    About.tsx              — project overview
supabase/
  config.toml              — edge function config
  functions/analyze/        — Gemini-backed AI extraction edge function
```

---

## Sample data

The database is seeded on first migration with:

- **12 villages** across Maharashtra districts (Raigad, Satara, Pune,
  Ratnagiri, Jalgaon, Kolhapur, Palghar, Ahmednagar) with population and
  per-category infrastructure-gap indices.
- **15 multilingual citizen requests** spanning all five categories and
  severities 3–5, in Hindi, Marathi, and English.

New reports submitted through the form are saved to the database and
immediately affect the priority scores and ranking on the dashboard.

---

## Running locally

The dev server runs automatically in this environment. To run elsewhere:

```bash
npm install
npm run dev
```

Open the app — the dashboard loads with seed data; the Report tab lets you
submit new complaints.

### Swapping in the real Gemini API

The edge function is already deployed. To use real Gemini:

1. Add a `GEMINI_API_KEY` secret to the Supabase project (edge function
   secrets).
2. The frontend automatically calls the edge function and falls back to
   the rule-based pipeline if the key is absent or the call fails.

No code changes required.

---

## Tech stack

- **React 18** + **Vite** + **TypeScript**
- **Tailwind CSS** for styling
- **Supabase** (PostgreSQL + Edge Functions)
- **Lucide React** for icons
- **Gemini AI** for production NLP (rule-based fallback for the demo)

---

## Positioning

NagrikAI is designed as a **Digital Public Good**: an open, extensible
architecture compatible with India's DPI ecosystem. New languages,
districts, and infrastructure categories can be added without re-
architecting the pipeline. The goal is a reusable layer between citizen
voice and government planning — not a closed chatbot.
