# cooper-unit1

A listing site and rental application flow for a single rental unit, built end to end so inquiries and applications come straight to the owner instead of through a marketplace.

## What it does
- Listing page with photos, details, and availability.
- Application form handling student and co-signer cases.
- Submissions saved to a database for tracking applicants.

## Why I built it
I built this for a local homeowner to list their apartment for sale. *Sensitive information has been removed*

## Stack
Vanilla HTML/CSS/JS, no framework; Airtable as the backend datasource; deployed as a static site with a small serverless function for writes; built with Claude as a coding assistant.

## Structure
- `index.html` — listing page.
- `application.html` — rental application form.
- `config.example.js` — endpoint configuration template.
- `worker.js` — Cloudflare Worker for secure writes.
- `SETUP.md` — owner deployment and security steps.
- `.gitignore` — excludes local secrets and dependencies.

## Running locally
Open `index.html` in a browser. Copy `config.example.js` to `config.js` and set the submission endpoint.

## Security notes
No credentials are stored in the repository. All writes go through a serverless function that holds the API token server-side as an environment variable. No applicant data is stored in the repository.

## Status
Live and in active use.
