# BharatBid AI

### Smart Tender Verification & Compliance Platform

BharatBid AI is a web-based prototype for streamlining government procurement workflows. It provides separate bidder and procurement officer portals for tender discovery, bid submission, document checks, compliance verification, officer decisions, and audit reporting.

> **Prototype notice:** This project is a demonstration application. Its bundled verification dataset is sample data, authentication is demo-only, and the optional cloud and AI integrations do not make it an official GeM service.

## Screenshots

### Sign-in

![BharatBid AI sign-in page](media/screenshot-1790190418796.png)

### Procurement officer dashboard

![Procurement officer dashboard with tender and bid overview](media/screenshot-1790190448535.png)

### Bidder dashboard

![Bidder dashboard with tenders and application overview](media/screenshot-1790190497695.png)

## Features

### Bidder portal

- View tenders and check eligibility against tender criteria.
- Maintain a company profile and compliance details.
- Create and save bid application drafts.
- Upload required documents, enter a financial quote, and submit an application.
- Track applications, bid verification status, notifications, and clarification requests.
- Respond to officer clarification requests.

### Procurement officer portal

- Create, update, and close procurement tenders.
- Review submitted bids and their attached documents.
- Run document extraction and compliance checks.
- View verification results, scores, risk levels, issues, and reports.
- Record a decision: qualify, disqualify, request clarification, or keep pending.
- Review audit events and export reports.

### Verification workflow

The verification pipeline compares bidder profile and application information with extracted document fields and a bundled prototype government dataset. It generates cross-check results, compliance issues, a score, risk classification, and an officer-facing report.

Document extraction uses a local simulated engine by default. Gemini OCR can optionally be configured for live extraction.

## Technology

- React 19 and TypeScript
- Vite
- React Router
- Tailwind CSS
- Supabase JavaScript client (optional cloud persistence and realtime updates)
- Gemini API (optional document extraction)
- Browser `localStorage` for demo authentication and local application data

## Getting started

### Requirements

- Node.js and npm installed. Use a Node.js release supported by the Vite version in `package.json`.
- Git, if cloning the repository.

### Install and run

```bash
git clone https://github.com/manii3m/BharatBid_AI_-_Smart_Tender_Verification_-_Compliance_Platform.git
cd BharatBid_AI_-_Smart_Tender_Verification_-_Compliance_Platform
npm install
npm run dev
```

Open the local address printed by Vite, usually `http://localhost:5173`.

### Demo accounts

| Portal | User ID / email | Password |
|---|---|---|
| Procurement Officer | `officer@demo.com` | `officer123` |
| Bidder | `bidder@demo.com` | `bidder123` |

These are public demonstration credentials, not secure accounts. Do not use them for real procurement or sensitive information.

## Optional integrations

### Supabase

The app runs without Supabase and uses browser storage as its local fallback. To enable the configured cloud features:

1. Create a Supabase project.
2. Run [`supabase_schema.sql`](supabase_schema.sql) in the Supabase SQL Editor.
3. Create a `.env.local` file in the project root:

   ```env
   VITE_SUPABASE_URL=https://YOUR_PROJECT_ID.supabase.co
   VITE_SUPABASE_ANON_KEY=YOUR_SUPABASE_ANON_KEY
   ```

4. Restart the Vite development server.

Use only a Supabase anon/public key in frontend configuration. Never put a service-role key in a `VITE_` variable. The current schema and row-level security policies are intended for prototyping; review and tighten authorization before any production use.

The SQL schema currently defines `profiles`, `tenders`, `applications`, and `application_documents`. Bids, verification reports, audit events, and notifications are primarily represented in the frontend and browser storage.

### Gemini OCR

Live OCR is optional. Without a Gemini API key, the app uses the simulated extraction engine. An officer can configure a key through the verification interface, or set `VITE_GEMINI_API_KEY` locally. Because frontend environment variables are included in browser code, do not treat a `VITE_` API key as a production secret.

## Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run TypeScript project checks and create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint |

## Project structure

```text
src/
  components/   Shared UI and layout components
  data/         Demo users, bidder profiles, tenders, bids, and dataset
  pages/        Bidder, officer, and login screens
  services/     Storage, Supabase, verification, audit, and notifications
  types/        TypeScript domain models
supabase_schema.sql
media/          Project screenshots and demo video
```

## Prototype limitations

- Login and role checks are demonstration-only; they are not production authentication.
- The government verification dataset is bundled prototype data, not a live registry or official government integration.
- Gemini OCR is optional and requires a separately configured API key.
- Supabase is optional, and the current database policies require a security review before real use.
- Most demo data, verification reports, audit events, and notifications are stored in the browser. Clearing browser storage may remove local demo changes.

This project is not affiliated with or endorsed by the Government of India or the Government e-Marketplace (GeM).
