# Product Requirements Document (PRD): Loan Eligibility Checker

| Field | Details |
| :--- | :--- |
| **Product Name** | Loan Eligibility Checker (Portfolio Project) |
| **Version** | v1.0 — Draft for Review (Step 1 of 6) |
| **Role Context** | Product Management Intern (AI & Automation) Portfolio Project |
| **Target Platform** | Mobile-friendly single-page web app (MVP) |
| **Status** | Draft — awaiting feedback before Step 2 |

> [!IMPORTANT]
> **Estimate Disclaimer (Must Appear on the Product):** This tool gives only an **estimate** based on sample rules. It is **not** a loan approval, loan offer, or credit decision. Actual eligibility depends on a lender's full checks and policies.

> [!NOTE]
> **Dummy Rules Notice:** All eligibility rules and numbers in this PRD (such as age 21–60, income Rs 20,000, 50% EMI cap, credit score 650, and 14% interest rate) are **sample dummy values** for this portfolio project. They are **not** real policies of any bank or loan company.

> [!TIP]
> **Privacy First:** This tool does **not** ask for personal identity details such as **name, phone number, email, PAN, or Aadhaar**. It runs locally in the user's browser in the MVP. `[Assumption]`

---

## 1. Problem Statement

Many people apply for loans without knowing whether they meet basic rules like minimum income, age limits, credit score, or how much existing EMI they can carry alongside a new loan. When they apply blindly:

- They may face rejection after spending time filling out long application forms.
- They may not understand **why** they were rejected or **what** to change before trying again.
- They may hesitate to check options on lender websites because forms often ask for phone numbers, PAN, or Aadhaar upfront. `[Assumption]`

**How this product helps:** A quick, no-login, privacy-friendly Loan Eligibility Checker lets users enter 7 simple numbers/choices and immediately see:
1. Whether they are likely eligible (or not) under the sample rules.
2. The maximum loan amount they may qualify for.
3. The estimated monthly EMI for their requested loan.
4. A plain-English reason behind the result.
5. Practical steps they can take to improve their chances.

*Note: No invented user research, survey counts, or rejection percentages are used in this document. The points above are problem hypotheses that would need validation with real users.* `[Assumption]`

---

## 2. Target Users

Because no user research has been conducted yet, the segments below are **assumed target users** `[Assumption]` to guide product decisions.

| User Segment | Who They Are `[Assumption]` | Main Need |
| :--- | :--- | :--- |
| **First-time Salaried Borrowers** | Working adults aged 21–35 earning a fixed monthly salary who want a personal loan for education, medical, travel, or home needs. | Know quickly if their salary and credit score are enough, and what EMI fits their budget. |
| **Self-Employed Individuals** | Freelancers, shop owners, or small business owners with monthly income who are unsure how lenders view their job type and existing EMIs. | Estimate a safe loan amount before sharing documents with a lender. |
| **Users with Existing EMIs** | Borrowers already paying one or more EMIs (e.g., phone, bike, or another loan) who want to know if they can afford an extra loan. | See how much EMI room is left under the 50% income limit. |
| **Users Comparing Amounts Before Applying** | Anyone exploring different loan amounts or tenures privately before submitting a real application. | Test "what-if" combinations without phone calls or sharing PAN/Aadhaar. |

---

## 3. Goals

### User Goals
- Check estimated loan eligibility in under 1 minute with minimal effort. `[Assumption]`
- Understand **in simple English** why they passed or failed the check.
- Get clear, specific next steps if they are not eligible or want a higher amount.
- Feel safe using the tool without giving name, phone, PAN, or Aadhaar.

### Product Goals
- Show transparent, repeatable calculations using clear sample rules.
- Reduce user confusion around basic eligibility terms (like EMI, tenure, and EMI-to-income ratio).
- Demonstrate clean separation between **deterministic rules** (for accurate, auditable decisions in MVP) and **future AI & Automation enhancements** (for v2).

### Portfolio Goals (For Job Application)
- Show end-to-end PM thinking: problem framing, requirements, edge cases, flows, wireframes, working MVP, and test cases.
- Highlight awareness of **responsible AI & automation** (transparency, explainability, privacy, and no black-box rejections).

---

## 4. Product Scope & Features (MVP)

### 4.1 User Inputs

No personal identity fields (name, phone, PAN, Aadhaar) are collected.

| # | Field | Type | Required | Rules / Notes |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **Age** | Whole number (years) | Yes | Sample rule: eligible if 21 to 60. Input sanity range: e.g., 18–80 so users who fail the rule still get a helpful reason instead of a vague error. `[Assumption]` |
| 2 | **Monthly Income** | Number (Rs) | Yes | Net monthly take-home income in Rs. `[Assumption]` Sample rule: minimum Rs 20,000. |
| 3 | **Job Type** | Choice (`Salaried` / `Self-Employed`) | Yes | Captured for future policy extensions and tailored improvement tips. In the sample rules, **both job types use the same thresholds**. `[Assumption]` |
| 4 | **Current EMIs** | Number (Rs/month) | Yes | Total of all active monthly EMIs. Can be `0`. Must not be negative. |
| 5 | **Credit Score** | Whole number | **Optional** | Range 300–900 if entered. `[Assumption]` Sample rule: below 650 means not eligible. |
| 6 | **Loan Amount** | Number (Rs) | Yes | Desired loan amount. Must be greater than 0. |
| 7 | **Tenure** | Whole number (months) | Yes | Repayment period in months (e.g., 6 to 84 months, or 6 to 60 months). `[Assumption: 6 to 84 months allowed in MVP]` |

### 4.2 Sample Eligibility Rules (Dummy Values)

All rules below are dummy values for demonstration only:

1. **Age Rule:** User must be between **21 and 60** years old (inclusive).
2. **Income Rule:** Monthly income must be at least **Rs 20,000**.
3. **EMI Cap Rule:** Total monthly EMIs (`Current EMIs + Estimated New EMI`) must be **50% of Monthly Income or less**.
4. **Credit Score Rule (when provided):** If a credit score is entered and it is **below 650**, the user is **not eligible**.
   - **When Credit Score is left blank `[Assumption]`:** Do **not** auto-reject the user. Evaluate all other rules, show a **provisional result** (e.g., "Eligible (Estimate — credit score not provided)"), and clearly note that lenders usually check credit score before approving.
5. **Interest Rate:** Fixed **14% per year** (reducing balance) for all calculations.

> [!NOTE]
> **Assumed Edge Rule for Job Type & Tenure:** Because the prompt gives one shared rule set, the MVP does **not** add an extra hidden penalty for self-employed users or a hidden "age at loan maturity" rejection rule. Instead, if `Age + (Tenure / 12) > 60`, we show a gentle informational warning note rather than a surprise rejection. `[Assumption]`

### 4.3 Calculations

Let:
- `P` = Requested Loan Amount (Rs)
- `r` = Monthly Interest Rate = `14 / 12 / 100` (approx. `0.0116667`)
- `n` = Tenure (months)

**1. Estimated Monthly EMI (reducing balance formula):**
```text
EMI = P × r × (1 + r)^n / ((1 + r)^n - 1)
```

**2. Maximum Total EMI Allowed:**
```text
Max Total EMI = 0.50 × Monthly Income
```

**3. Available EMI for New Loan:**
```text
Available EMI = Max Total EMI - Current EMIs
```

**4. Maximum Loan Amount (for the chosen tenure):**
- If `Available EMI <= 0`, then `Max Loan Amount = Rs 0`.
- Otherwise:
```text
Max Loan Amount = Available EMI × ((1 + r)^n - 1) / (r × (1 + r)^n)
```

*Rounding `[Assumption]`:* Round displayed EMI and Max Loan Amount to the nearest whole rupee (Rs) using Indian number formatting (e.g., `Rs 1,25,000`).

### 4.4 Check Logic & Output Priority

Every rule is evaluated independently so the user sees **all** reasons they passed or failed—not just the first error.

The user is marked **Eligible** only if **all** applicable rules pass:
- Age is 21–60
- Monthly Income >= Rs 20,000
- Credit Score is either empty OR >= 650 (up to 900)
- `Current EMIs + Estimated New EMI <= 0.50 × Monthly Income`

*(Note: If the user is eligible on age, income, and credit score, and `Available EMI > 0`, but their requested Loan Amount exceeds `Max Loan Amount`, the status is **Not Eligible for Requested Amount**, while still showing the smaller `Max Loan Amount` they **do** qualify for.)* `[Assumption]`

### 4.5 User Outputs (Result View)

| Output Element | Description |
| :--- | :--- |
| **Eligibility Status** | Clear badge: `Eligible` (or `Eligible — Provisional` if credit score skipped) / `Not Eligible`. |
| **Maximum Loan Amount** | Highest loan amount affordable under the 50% EMI cap for the selected tenure (Rs 0 if no EMI room left). |
| **Estimated Monthly EMI** | Estimated monthly EMI for the requested loan amount at 14% per year. |
| **EMI-to-Income Breakdown** | Simple summary: Current EMIs + New EMI vs. 50% limit (helps explain the math clearly). `[Assumption]` |
| **Reason(s)** | Short plain-English list explaining every failed rule (or confirming all checked rules passed). |
| **How to Improve** | Specific, action-oriented tips tied to the user's failed rules (e.g., lower requested loan amount to `Max Loan Amount`, increase tenure, reduce current EMIs, wait until age 21, build credit score above 650). |
| **Mandatory Disclaimer** | Clearly visible note: *"This result is only an estimate based on sample rules and is not a loan approval."* |
| **Recalculate / Edit Action** | Button to go back and adjust inputs quickly (e.g., try a lower loan amount or longer tenure). |

### 4.6 Where AI & Automation Fits (MVP vs. Future v2)

Keeping the MVP **100% rule-based** is deliberate: lending decisions must be explainable, consistent, and easy to audit.

| Capability | MVP (Included Now) | Future v2 (Not in MVP) |
| :--- | :--- | :--- |
| Eligibility check | Fixed, transparent rule engine | Configurable rules engine managed by Risk/Product teams |
| Reason & improvement tips | Template-based messages mapped to failed rules | AI explanation assistant answering follow-up questions in plain English / local languages |
| "What-if" suggestions | User manually edits amount/tenure and re-checks | Automated optimizer suggesting the best amount/tenure combination |
| Data entry | Manual form entry | Optional bank-statement / income-slip automation (with explicit consent) |

---

## 5. What Is Not Included (Out of Scope for MVP)

To keep the MVP focused, safe, and buildable as a single HTML file:

- No real loan application, lender submission, or loan approval.
- No collection or storage of **name, phone number, email, PAN, Aadhaar**, or bank details.
- No live credit bureau API calls (e.g., CIBIL/Experian) or KYC verification.
- No real bank/NBFC credit policy engine, risk-based interest rates, or processing fees/GST calculations.
- No user accounts, login, backend server, database, or saved history across devices.
- No chatbot/LLM integration in the MVP HTML file (saved as future scope above).
- No multi-language support (English only in MVP). `[Assumption]`
- No downloadable PDF report in MVP. `[Assumption]`
- No collateral-based, business, or home-loan-specific rules (assumes a simple unsecured personal-loan-style check). `[Assumption]`

---

## 6. Success Metrics

Since this is a portfolio concept without live traffic yet, **no baseline numbers or fake targets are invented**. The table below defines how success *would* be measured in a real pilot.

| Metric Category | Metric Name | How It Is Measured | Why It Matters |
| :--- | :--- | :--- | :--- |
| **Usability / Completion** | Form Completion Rate | `% of users who start entering inputs and click Check Eligibility` | Shows if the form is simple enough and free of friction. |
| **Speed** | Median Time to Result | `Time from page load to first result view` | Confirms the "under 1 minute" experience goal. `[Assumption]` |
| **Engagement** | Recheck / "What-If" Rate | `% of users who edit inputs and run a second check after seeing the first result` | Shows whether users actively use the tool to find an affordable amount. |
| **Understanding** | Result Clarity Rating | `Optional 1-click "Was this explanation clear?" feedback (Yes/No)` | Tests if the plain-English reasons and improvement tips actually help. |
| **Trust / Privacy** | Drop-off on Credit Score Field | `% leaving credit score blank vs. abandoning the form` | Validates whether making credit score optional reduces drop-off. |
| **Downstream (If Integrated)** | Pre-Check-to-Approval Ratio *(future)* | `Approval rate of applications started by eligible pre-check users vs. others` | Measures if the checker actually reduces wasted rejections. |

*Note: All numeric targets (e.g., exact completion % goal) are `[TBD — to be set after baseline pilot data is collected]`.*

---

## 7. Risks & Mitigations

| Risk | Likelihood / Impact `[Assumption]` | Mitigation in Product |
| :--- | :--- | :--- |
| **User mistakes the estimate for a guaranteed approval** | Medium / High | Show a clear disclaimer on both the form and the result screen. Use wording like "Estimated Eligibility" — never "Approved" or "Pre-Approved". |
| **Outdated or overly simple dummy rules mislead users** | High / Medium | Label rules clearly as sample values inside a visible "How this estimate works" note. Keep all rule values in one easy-to-edit config object in code. |
| **Blank credit score gives false confidence** | Medium / Medium | Mark result clearly as **"Provisional — credit score not checked"** and warn that a score below 650 would lead to rejection under the sample rules. |
| **Confusing math or hidden edge cases** (e.g., current EMIs > income, very high tenure, bad inputs) | Medium / Medium | Validate inputs cleanly with friendly error messages. Show the EMI breakdown clearly. Cover edge cases in Step 6 test cases. |
| **Privacy fear stops users from trying the tool** | Low / Medium | Do not ask for name, phone, PAN, or Aadhaar. State clearly that inputs are not saved or sent to any server. |
| **Bias / unfairness perception around Job Type** | Low / Medium | Keep rules identical across salaried and self-employed in MVP, and make it explicit to the user if future policies differ. |
| **Future AI hallucinations (when v2 AI tips are added)** | Medium / High (v2) | Keep all pass/fail decisions and numbers in the **rule engine**, never in an LLM. Only use AI to explain already-calculated outputs in simpler words. |

---

## 8. Assumptions Log (Consolidated)

Every assumption made in this PRD is listed here so you can confirm or change any of them:

1. **Product context:** Runs fully in the browser as a single HTML file with no backend, login, or data storage.
2. **No personal data:** Excludes name, phone, email, PAN, and Aadhaar.
3. **Income definition:** Monthly income means net (in-hand) monthly income in Indian Rupees (Rs).
4. **Job type rule:** Both `Salaried` and `Self-Employed` use the same dummy rules in the MVP (no extra hidden penalty).
5. **Blank credit score:** Treated as a *provisional* check rather than an automatic rejection, with a clear warning note.
6. **Credit score input range:** Valid range when entered is 300 to 900.
7. **Age input range:** Sanity range is 18 to 80 (so users aged 18–20 or 61–80 can submit and learn why they do not meet the 21–60 rule, rather than being blocked silently).
8. **Age at loan maturity:** If `Age + (Tenure / 12) > 60`, show a warning note only — do not reject, because the sample rule only states "Age 21 to 60".
9. **Tenure range:** Users can enter tenure between 6 and 84 months (0.5 to 7 years).
10. **Loan type & fees:** Treated as a simple personal-loan-style calculation; processing fees, GST, and insurance are excluded.
11. **Requested loan > Max Loan Amount:** Marked as "Not Eligible for Requested Amount" (which fails the 50% EMI cap), while still showing the smaller affordable `Max Loan Amount`.
12. **Interest rate:** Fixed at 14% per year using standard monthly reducing balance EMI formula.
13. **Rounding:** Displayed rupee amounts are rounded to the nearest whole rupee using Indian formatting (`Rs 1,25,000`).
14. **Language & output:** English only in MVP; no PDF download.
15. **User segments & problem hypotheses:** Not backed by real user research; listed as hypotheses to validate.

---

## 9. Open Questions Before Step 2

Please confirm or let me know if you want to change any of these:

1. **Blank credit score:** Keep it as *"Provisional (not auto-rejected)"*, or prefer treating blank credit score as a specific warning/minimum check?
2. **Tenure range:** Is **6 to 84 months** (or e.g. 6 to 60 months) good for your portfolio demo?
3. **Age input vs. rule:** Should someone aged 18–20 or 61–80 be allowed to click Submit and see the "Not Eligible — Age rule" result screen (recommended for UX), or be stopped by an inline validation error?
4. **Job type:** Keep identical rules for salaried and self-employed (simpler, matches your dummy rules), or add a sample note/difference for self-employed?
5. **AI & Automation positioning:** Is the "MVP rule engine + Future v2 AI & Automation" table helpful for your PM Intern (AI & Automation) application, or would you like to emphasize anything else (e.g., an example prompt/spec for the future AI explainer)?
