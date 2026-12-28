# SRI — Autonomous AI Email Assistant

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
