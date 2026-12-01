# harmonIQ

**CRM data-readiness studio for RevOps teams.** harmonIQ takes a messy CRM export, finds the problems that would break lead routing, reporting or segmentation, suggests evidence-backed fixes, and has a person approve each one before exporting a cleaned file with a change log.

**Live demo:** https://harmoniq-crm.vercel.app · Case study: https://www.justinchang.me/projects/harmoniq

![harmonIQ decision workspace](https://raw.githubusercontent.com/iamjustinc/Personal-Website/main/harmoniq-workspace.png)

> **Status: working demo on sample data.** The full upload → profile → review → export flow runs end to end, but issue detection currently runs on a built-in synthetic dataset. A CSV you upload is not yet parsed into the review queue (see [What's unfinished](#whats-mocked-or-unfinished)).

## Who it's for

Revenue, sales and business operations teams who clean CRM data before a routing change, campaign launch, quarterly report or territory plan. Spreadsheet cleanup is slow, and black-box automation is hard to trust for owner and segment fields. harmonIQ sits in between: deterministic checks find the issues, AI only weighs evidence, and a human decides.

## What you can do

1. **Upload** a CRM CSV (or use the sample) and choose a workflow mode: lead routing, campaign launch, quarterly reporting, account segmentation, enrichment import or territory planning.
2. **Attach reference context** (optional): a clean CRM reference export, ownership rules and a segment dictionary. Without these, harmonIQ will not propose a named owner.
3. **Profile** the dataset and see a readiness score plus issues ranked by impact on the selected workflow.
4. **Review** each of seven issue types in the decision workspace: missing owners, duplicate accounts, invalid emails, missing segments, inconsistent states, schema mismatches and naming format. Each finding shows current value, suggestion, confidence and reason. You can apply, skip or resolve exceptions manually.
5. **Export** a cleaned CSV and a change-summary CSV in which every change is labeled deterministic, reference-based or AI-reviewed. Progress can be saved and resumed in the browser.

## How the AI is constrained

`POST /api/recommend` calls OpenAI (`gpt-4o-mini` by default) with evidence gathered by deterministic code and a **bounded list of candidate values**. The model must pick one of those candidates or return "manual review required". The server rejects any value outside the list, and rejects owner or segment picks backed only by weak heuristics. With no API key the route returns 503 and the UI shows "AI unavailable; deterministic/reference fallback is active".

## Tech stack

Next.js 16 (App Router) · React 19 · TypeScript · Tailwind CSS 4 · OpenAI Chat Completions (called with `fetch`, no SDK)

## Run it locally

```bash
npm install
npm run dev
```

Open http://localhost:3000 (landing page) or http://localhost:3000/demo (workspace). To enable AI recommendations, add to `.env.local`:

```bash
OPENAI_API_KEY=...
OPENAI_MODEL=gpt-4o-mini   # optional
```

## What's mocked or unfinished

- **Uploaded CSVs aren't analyzed yet.** The upload screen keeps only the file name. Review, profile and workflow-impact counts come from about 80 synthetic records in `lib/data.ts`. The parsing and detection library (`runDetection`) accepts any record set but isn't wired to the UI. Reference-context files you attach *are* read.
- **AI reviews one representative record per issue type**, not every record.
- **Readiness score changes** per issue type are fixed values in `lib/workflows.ts`.
- All sample records, companies and people are fictional. The CSVs in the repository root (`messy_crm_export (1).csv`, `cleaned_crm_export.csv`, `transformation_log.csv`) and `real_reference_context_from_uploaded_files/` are sample inputs and outputs.
- No automated tests.

## Project layout

```text
app/                 landing page, /demo workspace, /api/recommend
components/          upload, profile, review and results screens
lib/issueDetection.ts  deterministic detection for the seven issue types
lib/referenceContext.ts  ownership rules, segment dictionary, CRM reference matching
lib/aiRecommendation.ts  client for the bounded AI recommendation
lib/workflows.ts     workflow modes and impact metrics
HANDOVER.md          detailed design notes and open work
```
