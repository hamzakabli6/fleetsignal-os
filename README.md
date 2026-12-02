# FleetSignal OS

Signal-to-CRM system for a fleet-electrification SaaS (fictional buyer: LadeWerk GmbH).
Reads public German signals (Jobsuche job postings, BNetzA charging register, EU TED tenders),
classifies them with Gemini, scores them with transparent rules, and creates HubSpot call tasks.

**Status:** Step 1 of 23 complete (workstation, accounts, repo). Work in progress.

## Principles
- Company-level data only, no personal data, no LinkedIn data.
- No automated cold outreach: outbound stops at a human-reviewed HubSpot task (UWG §7, GDPR).
- €0 stack: Python, GitHub Actions, Gemini free tier, HubSpot developer test account, Slack.

## Setup
1. `python3.12 -m venv .venv && source .venv/bin/activate`
2. `pip install requests python-dotenv`
3. Copy `.env.example` to `.env` and fill in your own keys (never commit `.env`).