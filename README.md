# ProofLearn — lecturer review prototype

ProofLearn is a browser-based demonstration for reviewing assignment text fairly and preparing follow-up questions. It offers a lecturer dashboard with sample activity, an assignment-review form, and a responsible-AI review guide. The project is a prototype, not an official Muni University service.

> **Important:** ProofLearn does not detect AI authorship, prove misconduct, or verify that citations and sources are real or support a claim. Treat its observations only as prompts for a fair human review. Use fictional or sample work; do not enter real student personal data.

## What it does

- Accepts text pasted into the review form or extracts readable text from `.docx` and text-based `.pdf` files (up to 10 MB). Scanned/image-only PDFs may not yield text.
- Uses simple local rules to flag items such as citation-like patterns, a references heading, broad wording, or claims about research. These are pattern matches, not source checks or AI-detection results.
- Generates discussion questions from the assignment title, text, and instructions; lets the reviewer add follow-up notes; and downloads a plain-text report.
- Includes sample assignment content and demo dashboard data.

Assignment text is processed in the browser by the review prototype; it is not sent to an AI service or stored on a project server. The page loads document-reading libraries from a CDN, so an internet connection is needed for those libraries. Do not use this statement as a substitute for institutional privacy review.

## Run locally

No build step or package installation is required for the review dashboard.

1. Download or clone this repository and open its folder.
2. Open `index.html` directly in a browser, or serve the folder with VS Code Live Server.
3. Choose **Review assignment**, load the included sample or enter fictional content, generate the review, and download the report if needed.

The current review page embeds its interactive JavaScript in `index.html` and links `style.css`. A separate `script.js` file is present in the repository but is not loaded by `index.html`, so editing it does not change the current page. Document extraction uses browser-loaded Mammoth and PDF.js libraries.

## Separate account page

`login.html` is a separate Supabase email/password account demonstration. It supports signup, email confirmation, sign-in, and sign-out when the Supabase project and browser configuration are available. It does **not** authenticate lecturer status, protect the public dashboard, or make its results secure. The public `index.html` prototype remains accessible without signing in. Account activity requires a network connection and a correctly configured Supabase project. Never put a Supabase secret or `service_role` key in browser code or in this repository; a publishable key is not a security boundary.

`AUTH-REVIEW.md` describes an isolated authentication review and its limitations. Its review notes should not be read as a production deployment approval.

## Limitations and safe use

- The checks are basic patterns, not an AI detector, plagiarism checker, source-verification service, or substitute for reading the original work.
- Citation formats vary; an apparent citation or bibliography heading does not prove a source is valid or relevant.
- Use a conversation, direct source checks, the student's explanation, and applicable institutional policy before reaching any academic decision.
- The dashboard's figures and activity are demo/sample data. This repository is not a production system and should not be used to make official academic-integrity decisions or process real student records.

## Project contents

- `index.html`, `style.css` — public review prototype; the current page's interactive JavaScript is embedded in `index.html`.
- `script.js` — separate JavaScript file not currently loaded by `index.html`.
- `login.html`, `auth-config.js`, `auth-common.js`, `login-auth.js` — separate account demo.
- `dashboard-auth.js` — authentication helper; the public dashboard does not currently load it as an access-control layer.
- `test-auth.cjs` — mocked checks for the account-page logic; these do not test real Supabase services, email delivery, browser navigation, or security policies.
- `AUTH-REVIEW.md` — review notes and additional account/security caveats.
