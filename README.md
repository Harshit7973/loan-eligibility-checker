# Loan Eligibility Checker — PM Portfolio Project

A mobile-friendly **Loan Eligibility Checker** built as a portfolio project for a **Product Management Intern (AI & Automation)** role.

**Live Demo:** [https://harshit7973.github.io/loan-eligibility-checker/](https://harshit7973.github.io/loan-eligibility-checker/)

> **Important Notice:** This tool gives only an **estimate** based on **sample dummy rules**—it is **not** a loan approval, offer, or credit decision. The eligibility check runs locally in your browser without asking for name, phone, PAN, or Aadhaar. Data is only sent if you choose to submit the **optional demo callback form** (with dummy details and explicit consent) to a configured n8n webhook URL.

---

## Features
- **Baseline Eligibility Checker:** Evaluates all rules independently (age, income, credit score optional, 50% EMI cap, 14% p.a. reducing balance), shows Max Loan Amount, Estimated EMI, EMI-to-income breakdown, plain-English reasons, and improvement tips.
- **3 Fictional Lender Comparison:** Compares **Horizon Finance** (baseline 14% p.a.), **Summit Bank** (stricter 11.5% p.a.), and **QuickStart NBFC** (flexible 18% p.a.) side by side using dummy rules.
- **Live "What-If" Sliders:** Drag Loan Amount and Tenure sliders to see EMI, Max Loan, total interest, status, and all 3 lenders update instantly.
- **Optional Demo Callback Form (n8n Webhook):** Collapsed by default, uses dummy data + required consent checkbox. Runs safely in **Demo Simulation Mode** (shows the JSON payload, makes no network call) when no webhook URL is configured.
- **Sample Data Dashboard:** Offline-friendly inline SVG charts illustrating outcomes, top failed rules, and fictional lender match rates—clearly labelled as **SAMPLE / DEMO DATA ONLY**.
- **About This Project Page:** Links directly to the PRD, User Stories, Mermaid User Flow, Wireframes/Figma notes, Test Cases, and GitHub repo.

## Sample Rules Used (Baseline — Dummy Values Only)
- **Age:** 21 to 60 years
- **Minimum Monthly Income:** Rs 20,000
- **EMI Cap:** All EMIs together must be 50% of monthly income or less
- **Credit Score (Optional):** Below 650 means not eligible (blank gives a *provisional* estimate)
- **Interest Rate:** 14% per year (reducing balance formula)

## Why Deterministic Rules First (AI & Automation Lens)
Lending decisions must be explainable, consistent, and auditable. In this MVP, all pass/fail checks and rupee calculations live in transparent rule objects (`RULES` and `LENDERS` inside `index.html`). Automation is demonstrated safely via an n8n-compatible webhook payload, while LLM Q&A explanations remain scoped as **v2 future work** grounded strictly in rule-engine outputs.

## Project Documentation
| Step | Deliverable |
| :--- | :--- |
| 1 | [PRD (Product Requirements Document)](docs/01-prd.md) |
| 2 | [User Stories & Acceptance Criteria](docs/02-user-stories.md) |
| 3 | [User Flow Diagram (Mermaid)](docs/03-user-flow.md) |
| 4 | [Wireframes & Figma Notes](docs/04-wireframes-figma-notes.md) |
| 5 | [Working Single-File MVP (`index.html`)](index.html) |
| 6 | [Test Cases (Functional, Wrong & Edge Inputs)](docs/05-test-cases.md) |

## Run Locally
Download or clone this repo and open `index.html` directly in any browser. No build tools, server, or external libraries required.
