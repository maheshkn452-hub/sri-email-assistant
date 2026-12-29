# SRI — Autonomous AI Email Assistant

## Use as an AI Agent Skill (Agensi)

Want to use **Sri Email Assistant** directly inside **Claude Code, Codex CLI, Cursor, or Gemini CLI**?

It's available as a security-verified skill on Agensi:

**[Get Sri Email Assistant on Agensi](https://www.agensi.io/skills/sri-email-assistant)**

- Automated Gmail triage (skips newsletters & no-reply clutter)
- Prompt-injection defense (`<untrusted_email>` guardrails)
- Context-aware reply drafting via your own Gemini API key & Gmail OAuth 2.0
- Flags sensitive emails (money, contracts) for human review


**Personal AI Automation Project | Python · Gmail API · Gemini API · Docker · Render · cron-job.org**

![Python](https://img.shields.io/badge/Python-3.11-3776AB) ![LLM](https://img.shields.io/badge/Model-Gemini%203.5--flash-4285F4) ![Hosting](https://img.shields.io/badge/Hosting-Render-46E3B7) ![Status](https://img.shields.io/badge/Status-Live%2024%2F7-287745)

| Project information | Details |
|---|---|
| Developer | Mahesha Kothuru Narayanaswamy |
| Repository | `maheshkn452-hub/sri-email-assistant` (Public) |
| Primary use case | Autonomous inbox monitoring, filtering & sub-1-minute email replies |
| AI engine | Google Gemini (`gemini-3.5-flash` with model fallbacks) |
| Email integration | Gmail API via OAuth 2.0 (Production mode with permanent refresh token) |
| Hosting & keep-alive | Render Web Service (Docker) + `cron-job.org` (Every 1 minute) |
| Current status | Live & automated 24/7 |
| Last updated | 28 December 2026 |

## Overview

`sri-email-assistant` (**SRI**) is a permanently running, zero-cost, cloud-hosted autonomous AI email assistant that monitors a Gmail inbox in real time, filters out automated notifications and security alerts, guards against reply loops and prompt injection, and drafts or sends context-aware replies using the Gemini API in under 60 seconds.

Hosted on Render and kept continuously awake via 1-minute HTTP health checks from `cron-job.org`, SRI combines a lightweight background polling thread with `threading.Lock()` synchronisation to deliver instant email handling without race conditions or paid server tiers.

1. **Continuous inbox polling:** Checks for unread emails every 15 seconds in the background and triggers instant checks on incoming HTTP pings from `cron-job.org`.
2. **Automated filtering & safety checks:** Skips automated senders (such as `no-reply@accounts.google.com`), prevents reply loops, and checks incoming content for prompt injection before calling the LLM.
3. **LLM response generation:** Routes legitimate unread messages to `gemini-3.5-flash` (with built-in model fallbacks) to generate accurate, context-aware email replies.
4. **Permanent OAuth 2.0 authentication:** Runs in Google Cloud **Production** mode with 2-Step Verification enabled so the OAuth refresh token never hits the 7-day Testing expiration limit.

## Architecture Diagram

```mermaid
flowchart TD
    A[cron-job.org<br/>Every 1 min HTTP Ping] -->|GET /| B[Render Web Service<br/>Docker Health Server :7860]
    B -->|Instant Trigger| C{threading.Lock}
    D[Background Polling Thread<br/>Every 15 seconds] -->|Scheduled Trigger| C
    C -->|Safe Execution| E[Gmail API<br/>OAuth 2.0 Production Token]
    E -->|Fetch Unread Emails| F{Filter & Safety Checks}
    F -->|no-reply / Security Alert / Loop| G[Skip & Mark Logged]
    F -->|Prompt Injection Check Passed| H[Google Gemini API<br/>gemini-3.5-flash + Fallbacks]
    H -->|Generate Context-Aware Reply| I[Gmail API<br/>Send / Draft Reply]
    I --> J[Recipient Receives Reply<br/>Under 60 Seconds]
```

## Features

- **Sub-1-minute response times:** Combines 15-second background polling with instant HTTP ping triggers from `cron-job.org`.
- **Race-condition protection:** Uses `threading.Lock()` so overlapping background polls and HTTP health-check pings never process or reply to the same email twice.
- **Smart sender & loop filtering:** Automatically skips `no-reply` and system security notifications while protecting against infinite reply loops.
- **Prompt injection defense:** Screens untrusted incoming email text before passing it to Gemini.
- **Model fallback resilience:** Falls back automatically if the primary Gemini model encounters transient errors or rate limits.
- **Zero-cost 24/7 cloud hosting:** Runs continuously within Render's 750 free monthly instance hours using an external keep-alive cron job.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Python 3.11 (local development via `.venv`) |
| Containerisation | Docker |
| Email API | [Gmail API](https://developers.google.com/gmail/api) (`gmail.readonly`, `gmail.compose`, `gmail.modify`) |
| Authentication | Google OAuth 2.0 (`google-auth`, `google-auth-oauthlib`) — Production mode |
| AI engine | [Google Gemini API](https://ai.google.dev/) (`gemini-3.5-flash`) |
| Concurrency & server | Python `threading.Lock()`, built-in HTTP health-check server (port `7860`) |
| Config & environment | `python-dotenv`, environment variables |
| Cloud hosting & ping | [Render](https://render.com/) + [cron-job.org](https://cron-job.org/) |

## Repository structure

```text
sri-email-assistant/
├── .gitignore                # Excludes .env, .venv/, token.json, and credentials.json
├── Dockerfile                # Container configuration for Render deployment
├── README.md                 # Project documentation
├── agent.py                  # Health server, Gmail polling loop, safety checks & Gemini replies
└── requirements.txt          # Python dependencies
```

## Local setup and commands

### 1. Clone the repository

```bash
git clone [https://github.com/maheshkn452-hub/sri-email-assistant.git](https://github.com/maheshkn452-hub/sri-email-assistant.git)
cd sri-email-assistant
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the root directory (never commit this file—it is ignored by `.gitignore`):

```text
GEMINI_API_KEY=your_gemini_api_key_here
GOOGLE_CREDENTIALS_JSON=your_oauth_client_credentials_json
GOOGLE_TOKEN_JSON=your_production_oauth_token_json
```

### 5. Generate a permanent `token.json` locally

Ensure your Google Cloud Console **OAuth consent screen / Audience** status is set to **In production** and 2-Step Verification (2SV) is enabled on your Google account.

```bash
rm -f token.json
python3 agent.py
```

1. Sign in via the browser prompt using `<your-gmail-address>` (if shown an unverified app notice, select **Advanced → Go to ... (unsafe) → Allow**).
2. Press `Ctrl + C` once the terminal confirms the assistant is active.
3. Copy the newly generated token to your clipboard (macOS):

```bash
cat token.json | pbcopy
```

### 6. Push updates to GitHub

```bash
git add .
git commit -m "Describe your change"
git push
```

## Cloud deployment (Render + cron-job.org)

1. Connect the repository to a **Web Service** on **Render** (Docker runtime).
2. Navigate to **Environment** in the Render dashboard and add the required environment variables:
   - `GEMINI_API_KEY`
   - `GOOGLE_CREDENTIALS_JSON`
   - `GOOGLE_TOKEN_JSON` (paste the contents generated in **In production** mode)
3. Click **Save, rebuild, and deploy** and verify the logs display:
   `Polling every 15s + instant HTTP ping checks.`
4. In [console.cron-job.org](https://console.cron-job.org), create a job pointing to your Render service URL:
   - **Schedule:** Every `1 minute`
   - **Enable job:** Switched **ON** and saved

## Limitations and future improvements

- **Render free monthly hours (750 hrs/month):** Keeping a single web service awake 24/7 uses ~720–744 hours/month, so `sri-email-assistant` should remain the only continuously pinged free service on that Render account.
- **OAuth token invalidation triggers:** While the Production refresh token does not expire after 7 days, changing the Google account password or revoking third-party access requires regenerating `token.json` once and updating `GOOGLE_TOKEN_JSON` on Render.
- **Gemini free-tier quota:** Routine inbox polling uses the Gmail API only; Gemini quota is only consumed when an unread non-automated email arrives.
- **Planned enhancements:** Integrate the **Google Calendar API** directly into `agent.py` so SRI can check real-time availability and schedule meetings automatically.

---

**Project status:** Deployed & running 24/7 on Render.
