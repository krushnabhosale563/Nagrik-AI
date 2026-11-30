# NagrikAI — 10-slide pitch deck content

## 1. Title
**NagrikAI: Your voice. Better infrastructure.**
An AI-powered citizen infrastructure intelligence platform.

## 2. The problem
Local infrastructure needs are often reported in fragmented ways. Decision-makers can struggle to see patterns across villages, compare urgency, and explain why one area needs attention first.

## 3. The solution
NagrikAI converts citizen concerns into structured, multilingual signals and groups them by village and issue category.

## 4. Citizen experience
A resident describes an issue in English, Hindi, or Marathi. The prototype detects language, suggests a category and severity, and shows a translation preview before submission.

## 5. Policymaker experience
A ranked dashboard shows priority areas, contributing factors, recent reports, and a recommended intervention for each village.

## 6. Explainable priority score
Score = 0.30 × request density + 0.25 × average severity + 0.20 × population affected + 0.25 × infrastructure gap. All factors are normalized to 0–100.

## 7. Responsible AI
AI supports human decision-making. It does not automate public spending. Production use requires ground-truth validation, transparent governance, privacy safeguards, and human review.

## 8. Technology
Vite web prototype; local browser persistence for the demo; optional Supabase/PostgreSQL backend; optional server-side Gemini extraction.

## 9. Roadmap
1. Validate the prototype with citizens and local planners.
2. Integrate verified village and infrastructure datasets.
3. Add secure backend submission, moderation, and analytics.
4. Pilot in selected districts and measure response outcomes.

## 10. Impact
Make community needs more visible, help planners identify concentrated infrastructure gaps, and make prioritization easier to explain.

## 3-minute demo script
- Start on the dashboard and explain the village priority ranking.
- Select a village and show the score breakdown and suggested intervention.
- Open Report an issue, select a village, and enter a complaint in Marathi, Hindi, or English.
- Show live extraction and submit the report.
- Return to the dashboard and show the report reflected in community signals.
- Close by emphasizing that the score is transparent decision support, not an automated spending decision.

## Short submission description
NagrikAI is a multilingual citizen infrastructure intelligence prototype. Residents can report local needs in English, Hindi, or Marathi. A lightweight AI-style pipeline detects language, categorizes the issue, estimates severity, and prepares a translation. Reports are grouped by village and contribute to an explainable priority score based on request density, severity, population affected, and infrastructure gap. The dashboard helps planners understand where needs are concentrated and why an intervention may be warranted. NagrikAI supports human judgment; it does not automate public spending.
