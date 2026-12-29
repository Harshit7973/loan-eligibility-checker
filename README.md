# Loan Eligibility Checker — PM Portfolio Project

A mobile-friendly **Loan Eligibility Checker** built as a portfolio project for a **Product Management Intern (AI & Automation)** role.

**Live Demo:** [https://harshit7973.github.io/loan-eligibility-checker/](https://harshit7973.github.io/loan-eligibility-checker/)

> **Important Notice:** This tool gives only an **estimate** based on **sample dummy rules**—it is **not** a loan approval, offer, or credit decision. It does **not** ask for name, phone number, email, PAN, or Aadhaar. Everything runs locally in your browser with no data saved or sent to any server.

---

## Problem
Many people apply for loans without knowing if they meet basic rules (age, income, existing EMIs, credit score) and may face rejection after filling out long forms. This tool lets users check estimated eligibility in under a minute with clear reasons and practical next steps.

## Sample Rules Used (Dummy Values Only)
- **Age:** 21 to 60 years
- **Minimum Monthly Income:** Rs 20,000
- **EMI Cap:** All EMIs together must be 50% of monthly income or less
- **Credit Score (Optional):** Below 650 means not eligible (blank gives a *provisional* estimate)
- **Interest Rate:** 14% per year (reducing balance formula)

## Why Deterministic Rules First (AI & Automation Lens)
Lending decisions must be explainable, consistent, and auditable. In this MVP, all pass/fail checks and rupee calculations live in a transparent rule engine (`RULES` object inside `index.html`). AI/automation features (plain-English Q&A explainer and automated "best-fit" amount/tenure suggestions) are intentionally scoped as **v2 future work** grounded only in rule-engine outputs.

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

## Rules & Honesty Note
- Written in simple English with assumptions marked explicitly in the docs.
- No invented user research, survey counts, or fake pilot metrics.
