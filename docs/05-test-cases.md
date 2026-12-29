# Test Cases: Loan Eligibility Checker (MVP)

| Field | Details |
| :--- | :--- |
| **Document** | Step 6 of 6 — Test Cases (Functional, Wrong & Edge Inputs) |
| **Tested Target** | [loan-eligibility-checker.html](../index.html) |
| **Aligned With** | [PRD](01-prd.md), [User Stories](02-user-stories.md), [User Flow](03-user-flow.md), [Wireframes](04-wireframes-figma-notes.md) |
| **Sample Rules** | Age 21–60 · Income Rs 20,000+ · Total EMI <= 50% · Score 650+ (if entered) · 14% p.a. |
| **Status** | Draft — awaiting your final review |

> [!NOTE]
> All numeric expected outputs below were computed and verified using Python with the exact same `14% p.a.` reducing-balance formula used in the MVP. The **Actual / Status** column is left as `Not Run (Manual)` so you can record results when testing the HTML file in your browser (desktop + mobile). No fake test pass counts are invented.

---

## 1. Happy Paths & Provisional Flows

| ID | Scenario | Inputs `(Age / Income / Job / EMIs / Score / Loan / Tenure)` | Expected Result | Actual / Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-01** | Standard Eligible (Salaried) | `28 / 50000 / Salaried / 5000 / 720 / 200000 / 24` | Status: **Eligible (Estimate)** · Max Loan: **Rs 4,16,555** · Est. EMI: **Rs 9,603/mo** · Total EMI: **Rs 14,603/mo** vs **Rs 25,000/mo** limit (**29%** of income) · All 4 rules show green check · Buffer tip shown. | Not Run (Manual) |
| **TC-02** | Standard Eligible (Self-Employed, 0 EMIs) | `35 / 50000 / Self-Employed / 0 / 780 / 500000 / 60` | Status: **Eligible (Estimate)** · Max Loan: **Rs 10,74,425** · Est. EMI: **Rs 11,634/mo** (**23%** of income) · Same rule thresholds as Salaried · Self-employed document tip shown. | Not Run (Manual) |
| **TC-03** | Credit Score Left Blank (Provisional) | `30 / 30000 / Salaried / 0 / (blank) / 150000 / 24` | Submits with no error · Status: **Eligible — Provisional** · Max Loan: **Rs 3,12,416** · Est. EMI: **Rs 7,202/mo** (**24%**) · Credit score row marked skipped with note that `< 650` fails · Next tip suggests checking score. | Not Run (Manual) |

---

## 2. Boundary & Rule-Specific Edge Cases

| ID | Scenario | Inputs `(Age / Income / Job / EMIs / Score / Loan / Tenure)` | Expected Result | Actual / Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-04** | Exact Minimums Pass | `21 / 20000 / Salaried / 0 / 650 / 100000 / 12` | Status: **Eligible (Estimate)** · Max Loan: **Rs 1,11,375** · Est. EMI: **Rs 8,979/mo** (**45%**, within **Rs 10,000/mo** limit). | Not Run (Manual) |
| **TC-05** | Exact Max Age + Maturity Warning | `60 / 40000 / Self-Employed / 0 / 700 / 100000 / 6` | Status: **Eligible (Estimate)** · Max Loan: **Rs 1,15,249** · Est. EMI: **Rs 17,354/mo** (**43%**) · Yellow warning box appears: loan finishes around age **60.5** (past age 60). | Not Run (Manual) |
| **TC-06** | Requested Loan Too High (Hard Rules Pass) | `28 / 40000 / Salaried / 5000 / 720 / 500000 / 24` | Status: **Not Eligible for Requested Amount** (amber banner) · Max Loan: **Rs 3,12,416** · Est. EMI: **Rs 24,006/mo** · Bar turns red: exceeds **Rs 20,000/mo** limit by **Rs 9,006/mo** (**73%** of income) · Tip suggests lowering loan to **Rs 3,12,416** or lengthening tenure. | Not Run (Manual) |
| **TC-07** | Requested Loan = Exact Max Loan | `28 / 40000 / Salaried / 5000 / 720 / 312416 / 24` | Status: **Eligible (Estimate)** (no rounding-error rejection!) · Est. EMI: **Rs 15,000/mo** · Total EMI: **Rs 20,000/mo** (**50%** exact) · Max Loan: **Rs 3,12,416**. | Not Run (Manual) |
| **TC-08** | Current EMIs = Exactly 50% of Income | `28 / 40000 / Salaried / 20000 / 720 / 50000 / 24` | Status: **Not Eligible** · Max Loan: **Rs 0** · Est. EMI: **Rs 2,401/mo** (**56%** of income) · Reason explains current EMIs leave no room under the 50% limit · Tip advises closing/reducing existing EMIs. | Not Run (Manual) |
| **TC-09** | Current EMIs > Monthly Income (Extreme Edge) | `32 / 30000 / Salaried / 35000 / 710 / 50000 / 12` | Status: **Not Eligible** · Max Loan: **Rs 0** (never negative!) · Est. EMI: **Rs 4,489/mo** · Bar caps cleanly at 100% width with no layout overflow · Summary shows **132%** of income, exceeds **Rs 15,000/mo** limit by **Rs 24,489/mo**. | Not Run (Manual) |
| **TC-10** | Credit Score 1 Point Below Minimum | `30 / 45000 / Salaried / 0 / 649 / 100000 / 12` | Status: **Not Eligible** · Credit score row fails (`649 < 650`) · Age, Income, EMI pass · Max Loan still shows **Rs 2,50,593** for reference · Credit score improvement tip shown. | Not Run (Manual) |
| **TC-11** | Age Just Below Rule (In 18–80 Input Range) | `20 / 30000 / Salaried / 0 / 700 / 50000 / 12` | **Allowed to submit** (not blocked on form) · Result screen: **Not Eligible** · Age row fails (`20 < 21`) · Tip says wait until age 21 · Max Loan: **Rs 1,67,062** · Est. EMI: **Rs 4,489/mo**. | Not Run (Manual) |
| **TC-12** | Age Just Above Rule (No Duplicate Maturity Warning) | `61 / 40000 / Self-Employed / 0 / 720 / 50000 / 12` | **Allowed to submit** · Result screen: **Not Eligible** · Age row fails (`61 > 60`) · **Yellow maturity warning stays hidden** (since Age > 60) · General tip for senior/co-applicant options shown. | Not Run (Manual) |
| **TC-13** | Income 1 Rupee Below Minimum | `28 / 19999 / Salaried / 0 / 700 / 50000 / 12` | Status: **Not Eligible** · Income row fails (`Rs 19,999 < Rs 20,000`) · Other 3 rules pass · Est. EMI: **Rs 4,489/mo** · Max Loan: **Rs 1,11,369**. | Not Run (Manual) |
| **TC-14** | Multiple Rules Fail Together | `19 / 15000 / Self-Employed / 10000 / 580 / 100000 / 12` | Status: **Not Eligible** · **ALL 4 failures listed together** (Age 19, Income Rs 15,000, Score 580, Current EMIs Rs 10,000 >= Rs 7,500 limit) · Max Loan: **Rs 0** · Tips address all 4 issues + Self-Employed tip. | Not Run (Manual) |
| **TC-15** | Loan Ends After Age 60 (Eligible + Warning) | `58 / 60000 / Salaried / 5000 / 750 / 200000 / 36` | Status: **Eligible (Estimate)** (not rejected!) · Max Loan: **Rs 7,31,473** · Est. EMI: **Rs 6,836/mo** (**20%**) · Warning box says repayment finishes around age **61**. | Not Run (Manual) |
| **TC-16** | Maximum Tenure Boundary (84 Months) | `30 / 40000 / Salaried / 0 / 720 / 100000 / 84` | Status: **Eligible (Estimate)** · Est. EMI: **Rs 1,874/mo** (**5%**) · Max Loan: **Rs 10,67,235** · No warning (ends at age 37). | Not Run (Manual) |
| **TC-17** | Tiny Loan Amount Edge (`Rs 1`) | `30 / 25000 / Salaried / 0 / 700 / 1 / 6` | No crash, `NaN`, or `Infinity` · Status: **Eligible (Estimate)** · Est. EMI rounds to **Rs 0/mo** · Max Loan: **Rs 72,030**. | Not Run (Manual) |

---

## 3. Wrong / Invalid Input Validation Cases

All cases below must **stay on the Input Form**, highlight the invalid field(s), show a simple plain-English error message, and focus the first invalid field.

| ID | Field / Case | Input Entered | Expected Inline Message / Behavior | Actual / Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-18** | Empty Form Submit | All fields blank, no Job Type selected | Form blocked · Error summary shows **6 highlighted fields** (Credit Score is *not* flagged because it is optional) · Focus jumps to Age. | Not Run (Manual) |
| **TC-19** | Age Below Input Range | `17` | *"Enter a whole number between 18 and 80."* | Not Run (Manual) |
| **TC-20** | Age Above Input Range | `81` | *"Enter a whole number between 18 and 80."* | Not Run (Manual) |
| **TC-21** | Decimal Age | `28.5` | *"Enter a whole number between 18 and 80."* | Not Run (Manual) |
| **TC-22** | Zero or Negative Income | `0` or `-10000` | *"Monthly income must be greater than 0."* | Not Run (Manual) |
| **TC-23** | Unselected Job Type | Neither radio clicked (all other fields valid) | Segmented buttons highlighted red · *"Please select Salaried or Self-Employed."* | Not Run (Manual) |
| **TC-24** | Blank or Negative Current EMIs | `(blank)` or `-500` | Blank: *"Please enter your current EMIs (enter 0 if none)."* · Negative: *"Current EMIs cannot be negative."* | Not Run (Manual) |
| **TC-25** | Credit Score Out of Range / Decimal | `299`, `901`, or `720.5` | Error stating credit score must be a whole number **300 to 900**, or left blank. | Not Run (Manual) |
| **TC-26** | Zero or Negative Loan Amount | `0` or `-50000` | *"Loan amount must be greater than 0."* | Not Run (Manual) |
| **TC-27** | Tenure Out of Range / Decimal | `5`, `85`, or `12.5` | Error stating tenure must be a whole number between **6 and 84 months**. | Not Run (Manual) |
| **TC-28** | Non-Numeric Text (`abc` / symbols) | Type or paste `abc` in a number field | Browser blocks non-numeric entry (or custom validator treats blank/invalid string safely with inline message; never produces `NaN`). | Not Run (Manual) |
| **TC-29** | Live Error Clearing | Trigger error on Age → type `25` | Red border and error message on Age disappear immediately upon typing. | Not Run (Manual) |

---

## 4. UI, Flow, Privacy, Disclaimer & Mobile Checks

| ID | Area | Check / Steps | Expected Result | Actual / Status |
| :--- | :--- | :--- | :--- | :--- |
| **TC-30** | Edit Inputs ("What-if") | Run TC-06 → click **Edit Inputs / Try Again** (top or bottom button) | Returns to Form with **all 7 previous values preserved** · Change loan to `300000`, resubmit → **Eligible (Estimate)**. | Not Run (Manual) |
| **TC-31** | Reset Button | Fill form + trigger an error → click **Reset** | All fields clear, Job Type unselects, all error borders/messages and error summary disappear. | Not Run (Manual) |
| **TC-32** | Rules Accordion | Click **How this estimate works** on Form AND Result screens | Expands cleanly to show all 5 dummy rules and EMI note/formula; clicking again collapses; `aria-expanded` toggles `false`/`true`. | Not Run (Manual) |
| **TC-33** | Estimate Disclaimer & Wording | Inspect Form screen and all 4 Result states | Both screens clearly state *"estimate only ... not a loan approval"* and dummy rules notice · Words *"Approved"*, *"Pre-Approved"*, or *"Guaranteed"* never appear as outcomes. | Not Run (Manual) |
| **TC-34** | Privacy / No Personal ID | Inspect form + open browser DevTools (Network & Application tabs) | No fields for name, phone, email, PAN, or Aadhaar · **0 network requests** made on submit · Nothing saved in `localStorage`, `sessionStorage`, or cookies. | Not Run (Manual) |
| **TC-35** | Mobile Responsiveness | Open in DevTools mobile view (`360 × 740` and `390 × 844`) | Single clean column, zero horizontal scrolling, buttons `>= 44px` tall, metric cards fit neatly (stack cleanly below `340px`). | Not Run (Manual) |
| **TC-36** | Keyboard Accessibility | Tab through Form → select Job Type with arrow keys → Enter to submit | Visible focus rings on every input/button/toggle; semantic labels linked properly; Enter submits form. | Not Run (Manual) |

---

## 5. Known Limitations / Watchlist for v2 `[Assumption]`

- **Floating-point tolerance:** A `Rs 0.01` buffer is used so entering the exact rounded `Max Loan Amount` does not fail due to decimal rounding (see `TC-07`).
- **Tiny loan rounding (`TC-17`):** A loan of `Rs 1` over 6 months rounds its EMI to `Rs 0/mo`; in a real product you would set a realistic minimum loan amount (e.g., `Rs 10,000`).
- **Manual entry only:** Indian comma-formatted pastes like `"1,00,000"` into HTML `<input type="number">` are stripped or rejected by browsers; a future version could switch to text input with automatic comma formatting.
