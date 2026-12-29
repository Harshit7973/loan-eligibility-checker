# User Flow Diagram: Loan Eligibility Checker

| Field | Details |
| :--- | :--- |
| **Document** | Step 3 of 6 — User Flow Diagram (Mermaid) |
| **Aligned With** | [PRD](01-prd.md) & [User Stories](02-user-stories.md) |
| **Status** | Draft — awaiting feedback before Step 4 |

> [!NOTE]
> All rules shown below are **dummy sample values** (Age 21–60, Income Rs 20,000+, Total EMI 50% or less, Credit Score 650+, 14% p.a.). No name, phone, email, PAN, or Aadhaar is requested anywhere in the flow.

---

## 1. End-to-End User Flow

```mermaid
flowchart TD
    Start(["User opens Loan Eligibility Checker"]) --> Form["Input Form Screen (Estimate Disclaimer + No Personal ID Notice)"]

    Form --> HowToggle{"Clicks 'How this estimate works'?"}
    HowToggle -- Yes --> InfoPanel["Expand panel: 5 dummy rules + EMI formula note"]
    InfoPanel --> Form
    HowToggle -- No --> Action{"User clicks button"}

    Action -- Reset --> Clear["Clear all 7 fields and hide errors"]
    Clear --> Form

    Action -- "Check Eligibility" --> Validate{"All inputs valid?"}
    Validate -- "No (missing or invalid range)" --> InlineErr["Show inline errors and focus first error field"]
    InlineErr --> Form

    Validate -- "Yes (Credit Score may be blank)" --> Calc["Run EMI & Max Loan Calculation (14% p.a. reducing balance)"]
    Calc --> Eval["Evaluate all 4 sample rules independently (do not stop early)"]

    Eval --> HardCheck{"Do Age, Income, Credit Score, and Available EMI > 0 all pass?"}
    HardCheck -- No --> NotElig["Status: Not Eligible"]
    HardCheck -- Yes --> LoanCheck{"Is Requested Loan <= Max Loan Amount?"}

    LoanCheck -- No --> OverAmt["Status: Not Eligible for Requested Amount"]
    LoanCheck -- Yes --> ScoreCheck{"Was Credit Score entered?"}

    ScoreCheck -- No --> Prov["Status: Eligible — Provisional"]
    ScoreCheck -- Yes --> Elig["Status: Eligible (Estimate)"]

    NotElig --> AgeWarn{"Age + Tenure/12 > 60?"}
    OverAmt --> AgeWarn
    Prov --> AgeWarn
    Elig --> AgeWarn

    AgeWarn -- Yes --> AddWarn["Attach gentle warning note (loan ends after age 60)"]
    AgeWarn -- No --> Result["Result Screen"]
    AddWarn --> Result

    Result --> ResultItems["Show Status, Max Loan, Estimated EMI, EMI Breakdown, All Reasons, Improvement Tips, Disclaimer"]
    ResultItems --> NextStep{"User chooses next step"}
    NextStep -- "Edit Inputs / Try Again" --> FormKeep["Return to Form with previous values kept"]
    FormKeep --> Form
    NextStep -- "Done / Close tab" --> End(["Exit (no data saved or sent)"])
```

---

## 2. Independent Rule Evaluation Flow (Inside the Rule Engine)

Unlike a chain that stops at the first error, the engine checks **every rule** so the user sees **all** reasons and tailored tips together (per US-05).

```mermaid
flowchart LR
    Inputs["Validated Inputs (7 fields)"] --> R1["Rule 1: Age 21 to 60?"]
    Inputs --> R2["Rule 2: Income >= Rs 20,000?"]
    Inputs --> R3["Rule 3: Credit Score blank or >= 650?"]
    Inputs --> R4["Rule 4: Current EMIs + New EMI <= 50% of Income?"]
    Inputs --> W1["Warning Only: Age + Tenure/12 > 60?"]

    R1 --> Collect["Collect ALL pass/fail results"]
    R2 --> Collect
    R3 --> Collect
    R4 --> Collect
    W1 --> Collect

    Collect --> MapTips["Attach plain-English reason and How to Improve tip for each rule"]
    MapTips --> StatusOut["Assign final status badge"]
```

---

## 3. Edge Paths Summary

| Scenario | Where It Goes in Flow | Outcome Shown |
| :--- | :--- | :--- |
| Required field left blank or negative EMI | `Validate` → `InlineErr` → `Form` | Stays on form with simple inline message |
| Age is `18–20` or `61–80` `[Assumption]` | Passes `Validate` → Fails `Rule 1` | Result screen: **Not Eligible** + age tip |
| Age is `< 18` or `> 80` `[Assumption]` | Blocked at `Validate` → `InlineErr` | Stays on form asking for valid age (18–80) |
| Credit score left blank `[Assumption]` | Passes `Validate` → `ScoreCheck (No)` | If other rules pass: **Eligible — Provisional** + reminder |
| Current EMIs >= 50% of income | `Available EMI <= 0` → Fails `HardCheck` | **Not Eligible**, `Max Loan Amount = Rs 0` |
| Age, income, score pass, but requested loan > max loan `[Assumption]` | Passes `HardCheck` → Fails `LoanCheck` | **Not Eligible for Requested Amount**, shows smaller Max Loan |
| `Age + (Tenure / 12) > 60` (with Age <= 60) `[Assumption]` | `AgeWarn (Yes)` → `AddWarn` | Warning note only; does not cause rejection |
| Multiple rules fail at once | All 4 rules evaluated in parallel | Result lists **every** failed reason and tip |
| User clicks "Edit Inputs / Try Again" | `FormKeep` → `Form` | Previous entries stay filled for quick "what-if" checks |

---

## Open Check Before Step 4

Please check the diagrams and tell me if you want any changes—for example:
1. Notice one tiny detail on `AgeWarn`: should the *"loan ends after age 60"* warning show **only when `Age <= 60`**, or always when `Age + Tenure/12 > 60`? *(Showing it only when `Age <= 60` avoids repeating the age message when the user is already over 60.)*
2. Should there be a **quick "Try Max Eligible Loan" button** on the `Not Eligible for Requested Amount` result screen that jumps straight to recalculating with the smaller amount, or keep just **"Edit Inputs / Try Again"** for a simpler MVP?

Reply with any edits, or say **"go ahead"** for **Step 4 (Wireframes for each screen, with Figma notes)**.
