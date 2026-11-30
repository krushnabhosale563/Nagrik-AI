# NagrikAI — Citizen Infrastructure Intelligence

A GitHub-ready, login-free prototype that turns citizen-reported infrastructure needs into explainable village priorities. Built as a lightweight Vite app with no frontend framework dependency and no required API keys.

## Features

- Citizen issue submission in English, Hindi, and Marathi
- Live rule-based language detection, category classification, severity estimate, sentiment, and translation preview
- Policymaker dashboard with village ranking and an explainable four-factor Priority Score
- Category distribution, language mix, recent reports, and area-level intervention suggestions
- Responsive layout for desktop and mobile
- Browser persistence using `localStorage`
- No login or sign-up flow

## Run locally

Requires Node.js 18+.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

## Deploy to GitHub Pages

1. Push this folder to a GitHub repository.
2. In GitHub, open **Settings → Pages**.
3. Select **Deploy from a branch**, choose `main` and `/ (root)` only if you commit the built output (not recommended for Vite), or use the GitHub Actions workflow below.
4. The included workflow builds the app and deploys `dist/` automatically when you push to `main`.

## Priority Score

Each factor is normalized to 0–100:

```text
Score = 0.30 × requestDensity
      + 0.25 × avgSeverity
      + 0.20 × populationAffected
      + 0.25 × infrastructureGap
```

The prototype uses seeded Maharashtra village data and local browser reports. It is a demonstration model, not an official government ranking. The AI/rule-based extraction supports human review; it does not automate public spending.

## Data and privacy

Reports submitted in this demo are stored in the current browser's `localStorage`. They are not sent to a server. Do not submit names, phone numbers, precise addresses, or sensitive personal information. A real deployment needs a secure backend, validation, abuse prevention, retention controls, a public privacy policy, and a grievance contact.

## Production integration (optional)

The prototype is intentionally runnable without credentials. For a production version, connect a backend such as Supabase:

- `villages`: village name, district, population, infrastructure gap
- `citizen_requests`: village, original text, detected language, translated text, category, severity, sentiment, created timestamp
- `analyze` server function: call Gemini or another LLM provider server-side; never expose API keys in browser code
- Apply database Row Level Security and rate limiting; define public-submission policies carefully

Suggested Supabase SQL is in [`supabase/schema.sql`](supabase/schema.sql). The schema is a starting point and must be reviewed before public deployment.

## Project structure

```text
nagrikai-prototype/
├── .github/workflows/deploy.yml
├── public/favicon.svg
├── src/main.js
├── src/style.css
├── supabase/schema.sql
├── index.html
├── package.json
├── PITCH.md
└── README.md
```

## License

MIT — see [LICENSE](LICENSE).
