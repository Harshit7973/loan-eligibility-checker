# User Stories & Acceptance Criteria: Loan Eligibility Checker

| Field | Details |
| :--- | :--- |
| **Document** | Step 2 of 6 — User Stories & Acceptance Criteria |
| **Aligned With** | [prd_loan_eligibility_checker.md](01-prd.md) (v1.0, Approved) |
| **Priority Labels** | **Must** (core MVP) · **Should** (helpful in MVP) · **Future (v2)** (not in MVP) |
| **Status** | Draft — awaiting feedback before Step 3 |

> [!IMPORTANT]
> All rules used in these stories (age 21–60, income Rs 20,000, 50% EMI cap, credit score 650, interest rate 14% p.a.) are **dummy sample values**, not real lender policies. Every result screen shows an **estimate-only disclaimer**. No story collects name, phone, email, PAN, or Aadhaar.

---

## Epic 1: Entering Details & Input Validation

### US-01 — Enter loan details without sharing personal identity *(Must)*
**Story:** As a first-time borrower, I want to enter only basic financial details (without name, phone, email, PAN, or Aadhaar), so that I can check my eligibility safely and quickly.

**Acceptance Criteria:**
- **Given** I open the Loan Eligibility Checker,
  **When** I look at the form,
  **Then** I see exactly 7 input fields: Age, Monthly Income (Rs), Job Type (`Salaried` / `Self-Employed`), Current EMIs (Rs/month), Credit Score (optional), Loan Amount (Rs), and Tenure (months).
- **Given** I inspect the entire form,
  **When** I check for personal fields,
  **Then** there are no fields for name, phone number, email, PAN, Aadhaar, address, or bank account.
- **Given** I open the app on a mobile phone (around 360px wide),
  **When** I fill out the form,
  **Then** inputs stack cleanly in one column, labels are readable, and numeric keypads appear for number inputs. `[Assumption]`
- **Given** I submit the form,
  **When** the check runs,
  **Then** no data is sent to an external server or saved after I close/refresh the tab. `[Assumption]`

---

### US-02 — Skip the optional credit score *(Must)*
**Story:** As a user who does not know my credit score, I want to leave the Credit Score field blank, so that I can still get an estimated result.

**Acceptance Criteria:**
- **Given** I fill all other 6 required fields with valid values,
  **When** I leave Credit Score blank and click "Check Eligibility",
  **Then** the form submits without showing a "required field" error.
- **Given** all other rules pass and Credit Score is blank,
  **When** the result appears,
  **Then** the status reads **"Eligible — Provisional"** (not plain "Eligible") with a clear note that credit score was not checked and a score below 650 would fail the sample rule.

---

### US-03 — Get clear validation errors for invalid inputs *(Must)*
**Story:** As a user filling the form, I want clear, simple error messages when I enter missing or impossible values, so that I can fix them before calculating.

**Acceptance Criteria:**
- **Given** I leave any required field blank (Age, Monthly Income, Job Type, Current EMIs, Loan Amount, or Tenure),
  **When** I click "Check Eligibility",
  **Then** the check does not run, and each missing field shows a simple message (e.g., *"Please enter your monthly income"*).
- **Given** I enter invalid values:
  - Age below 18, above 80, or not a whole number `[Assumption]`
  - Monthly Income `<= 0`
  - Current EMIs `< 0`
  - Credit Score (if entered) below 300, above 900, or not a whole number `[Assumption]`
  - Loan Amount `<= 0`
  - Tenure below 6, above 84, or not a whole number `[Assumption]`
  **When** I click "Check Eligibility",
  **Then** each invalid field shows a clear message explaining the allowed range, and focus moves to the first error field.
- **Given** I fix an invalid field,
  **When** I type a valid value,
  **Then** the error message for that field disappears.

---

### US-04 — Choose Job Type *(Must)*
**Story:** As a salaried or self-employed user, I want to select my job type, so that the checker can tailor improvement tips appropriately without hiding unfair rules.

**Acceptance Criteria:**
- **Given** I look at the Job Type field,
  **When** I choose an option,
  **Then** I can pick either `Salaried` or `Self-Employed`.
- **Given** I select `Self-Employed` vs. `Salaried` with identical numbers,
  **When** the check runs,
  **Then** both use the exact same sample eligibility thresholds in the MVP. `[Assumption]`
- **Given** I see improvement tips after a failed check,
  **When** tips are displayed,
  **Then** a short tailored line reflects my chosen job type where helpful (e.g., consistent bank/income proof reminder for self-employed, or payslip/existing EMI review for salaried). `[Assumption]`

---

## Epic 2: Eligibility Rules & Calculations

### US-05 — Check every sample rule independently *(Must)*
**Story:** As a borrower, I want every eligibility rule checked even if one rule fails, so that I see **all** reasons at once instead of fixing one problem only to hit another.

**Acceptance Criteria:**
- **Given** my inputs fail multiple rules (for example, age 19, income Rs 15,000, and credit score 600),
  **When** I click "Check Eligibility",
  **Then** the result lists **all three** failed reasons together (not just the first one).
- **Given** the rule engine runs,
  **When** it evaluates my inputs,
  **Then** it applies these exact dummy rules:
  1. Age is 21 to 60 (inclusive).
  2. Monthly Income is Rs 20,000 or more.
  3. Credit Score is either blank OR 650 to 900.
  4. `Current EMIs + Estimated New EMI` is 50% of Monthly Income or less.
  5. Interest rate is 14% per year (reducing balance).

---

### US-06 — Handle out-of-range age cleanly *(Must)*
**Story:** As an applicant aged 18–20 or 61–80, I want to submit the form and see why I am not eligible on the result screen, so that I understand the rule instead of feeling blocked by a generic error.

**Acceptance Criteria:**
- **Given** I enter Age `19` or `65` (within the 18–80 sanity range) and valid values for all other fields,
  **When** I click "Check Eligibility",
  **Then** the app shows the **Result Screen** with status **Not Eligible**, lists the age rule (`21 to 60 years`) as a failed reason, and still displays the estimated EMI for reference. `[Assumption]`

---

### US-07 — Calculate Estimated EMI and Maximum Loan Amount *(Must)*
**Story:** As a borrower, I want to see the estimated monthly EMI for my requested loan and the maximum loan I can afford, so that I know what fits within the 50% EMI limit.

**Acceptance Criteria:**
- **Given** valid Loan Amount `P`, Tenure `n`, and annual rate `14%`,
  **When** the check runs,
  **Then** Estimated EMI is calculated using the reducing-balance formula with `r = 14 / 12 / 100`, rounded to the nearest whole rupee, and formatted in Indian style (e.g., `Rs 4,801`).
- **Given** `Max Total EMI = 0.50 × Monthly Income` and `Available EMI = Max Total EMI - Current EMIs`:
  - **When** `Available EMI > 0`, **Then** `Max Loan Amount` is calculated from `Available EMI` over tenure `n` at 14% p.a., rounded to the nearest whole rupee.
  - **When** `Available EMI <= 0`, **Then** `Max Loan Amount` is displayed as **`Rs 0`** (never a negative number).
- **Given** my Current EMIs alone are already above 50% of my Monthly Income,
  **When** the result appears,
  **Then** the EMI cap rule fails with a clear explanation showing current EMIs vs. the 50% limit.

---

### US-08 — Show a gentle warning when tenure extends past age 60 *(Should)*
**Story:** As a user nearing age 60, I want a heads-up if my loan repayment continues past age 60, so that I am not surprised by real lender policies later.

**Acceptance Criteria:**
- **Given** `Age <= 60` and `Age + (Tenure / 12) > 60`,
  **When** the result appears,
  **Then** the user is **not** automatically rejected by this alone, `[Assumption]`
  **And** a visible warning note says that the loan ends after age 60 and real lenders may require a shorter tenure.

---

## Epic 3: Clear Results & Improvement Guidance

### US-09 — View an Eligible (or Provisional) result *(Must)*
**Story:** As an eligible borrower, I want to see a clear confirmation alongside my key numbers, so that I can quickly decide if the EMI fits my budget.

**Acceptance Criteria:**
- **Given** all checked rules pass and Credit Score was entered (`650–900`),
  **When** the result screen loads,
  **Then** it shows:
  - Status badge: **Eligible (Estimate)**
  - **Maximum Loan Amount**
  - **Estimated Monthly EMI** (for the requested loan)
  - **EMI-to-Income Breakdown** (`Current EMIs + New EMI` compared to `50% of income` limit)
  - Short reason confirming all checked rules passed
  - Optional helpful note (e.g., remind that keeping EMIs comfortably below 50% gives extra safety buffer)
  - Mandatory estimate-only disclaimer
- **Given** all checked rules pass and Credit Score was left blank,
  **When** the result screen loads,
  **Then** the status badge reads **Eligible — Provisional** and reminds the user that credit score was not checked.

---

### US-10 — View a Not Eligible result with plain-English reasons *(Must)*
**Story:** As an applicant who does not qualify, I want to know clearly why—including whether only my requested amount is too high—so that I do not feel confused or discouraged.

**Acceptance Criteria:**
- **Given** Age, Income, and Credit Score pass, `Available EMI > 0`, and my requested Loan Amount is higher than `Max Loan Amount`,
  **When** the result screen loads,
  **Then** the status badge reads **Not Eligible for Requested Amount**, `[Assumption]`
  **And** the screen highlights the smaller **Maximum Loan Amount** I *could* consider for the same tenure.
- **Given** one or more hard rules fail (Age, Income, Credit Score `< 650`, or `Available EMI <= 0`),
  **When** the result screen loads,
  **Then** the status badge reads **Not Eligible**, and every failed rule appears as a separate, plain-English bullet with actual vs. required value (e.g., *"Your monthly income is Rs 18,000, below the sample minimum of Rs 20,000."*).

---

### US-11 — Get specific "How to Improve" steps *(Must)*
**Story:** As a user who failed one or more rules, I want actionable suggestions linked directly to my situation, so that I know what to do before applying for a real loan.

**Acceptance Criteria:**
- **Given** each possible failed rule,
  **When** that rule fails,
  **Then** at least one specific improvement tip appears:
  - **Age < 21:** Wait until age 21 to apply under these sample rules.
  - **Age > 60:** Check lender products designed for senior/retired borrowers or apply with an eligible co-applicant (general tip).
  - **Income < Rs 20,000:** Increase documented monthly income or apply once income reaches Rs 20,000.
  - **Credit Score < 650:** Pay existing EMIs/bills on time, reduce credit card usage, and re-check once the score reaches 650 or more.
  - **EMI > 50% (with `Available EMI > 0`):** Lower requested loan amount to `Max Loan Amount` or below, **or** try a longer tenure (up to 84 months), **or** pay off an existing EMI first.
  - **Current EMIs >= 50% (`Available EMI <= 0`):** Reduce or close existing EMIs before taking a new loan.
- **Given** the user is **Eligible** (or Provisional),
  **When** the result screen loads,
  **Then** it shows a short "Next tip" (for example, check your credit score if skipped, or avoid maxing out the full 50% EMI limit).

---

## Epic 4: Trust, Transparency & Re-checking

### US-12 — Always see the estimate disclaimer and sample-rule notice *(Must)*
**Story:** As a user, I want to clearly know this is only an estimate using sample rules, so that I never mistake it for a real loan approval.

**Acceptance Criteria:**
- **Given** I view the form screen OR the result screen,
  **When** I scan the page,
  **Then** a visible notice states: *"This result is only an estimate based on sample rules and is not a loan approval."*
- **Given** I look for words describing the outcome,
  **When** the status appears,
  **Then** the app never uses misleading words like *"Approved"*, *"Guaranteed"*, or *"Pre-Approved"*.

---

### US-13 — Edit inputs and re-check quickly ("What-if") *(Must)*
**Story:** As a user testing options, I want to edit my loan amount or tenure right after seeing the result without retyping all 7 fields, so that I can quickly find an affordable plan.

**Acceptance Criteria:**
- **Given** I am on the result screen,
  **When** I click **"Edit Inputs / Try Again"**,
  **Then** I return to the form with all my previous values still filled in.
- **Given** I am on the form screen,
  **When** I click **"Reset"**,
  **Then** all fields clear back to blank/default and any error messages disappear.

---

### US-14 — View how the estimate works *(Should)*
**Story:** As a curious user, I want to expand a short "How this estimate works" section, so that I can see the sample rules and 14% interest rate behind the answer.

**Acceptance Criteria:**
- **Given** I am on the form or result screen,
  **When** I open "How this estimate works",
  **Then** I see the 5 dummy rules (age 21–60, income Rs 20,000, 50% EMI cap, credit score 650, 14% p.a.) and a short note explaining EMI in plain English.

---

## Epic 5: Future Scope Backlog *(Not in MVP — For Portfolio Context)*

These stories are intentionally excluded from the single-file HTML MVP to show how AI & Automation can be layered safely in a future v2:

### US-15 — Ask follow-up questions with an AI explainer *(Future v2)*
**Story:** As a confused borrower, I want to ask plain-English follow-up questions (e.g., *"Why does a longer tenure change my max loan?"*), so that I can understand the result in my own words.
- **Key Guardrail:** AI only explains outputs already calculated by the deterministic rule engine; it never changes pass/fail status or invents numbers.

### US-16 — Automated "best-fit" loan suggestion *(Future v2)*
**Story:** As a user who requested too high an amount, I want the checker to automatically suggest 2–3 realistic amount/tenure pairs that keep my EMI under 50% (and finish before age 60), so that I do not have to guess manually.

---

## Open Check Before Step 3

Please review these stories and acceptance criteria. Let me know if you want to add, remove, or edit any story—for example:
1. Should **US-14 ("How this estimate works")** be kept in the MVP?
2. Are the **Must** vs. **Should** vs. **Future (v2)** labels right for your portfolio?
3. Want any change to the exact wording of the **status badges** (`Eligible (Estimate)`, `Eligible — Provisional`, `Not Eligible for Requested Amount`, `Not Eligible`)?

Reply with edits, or say **"go ahead"** for **Step 3 (User flow diagram in Mermaid)**.
