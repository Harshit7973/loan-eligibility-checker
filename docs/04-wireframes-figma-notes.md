# Screen Wireframes & Figma Notes: Loan Eligibility Checker

| Field | Details |
| :--- | :--- |
| **Document** | Step 4 of 6 — Wireframes & Figma Notes |
| **Aligned With** | [PRD](01-prd.md), [User Stories](02-user-stories.md), [User Flow](03-user-flow.md) |
| **Layout Approach** | Mobile-first single column (`390px`), centered card (`max-width: 600px`) on desktop `[Assumption]` |
| **Status** | Draft — awaiting feedback before Step 5 |

> [!NOTE]
> Every screen includes the estimate-only disclaimer and dummy-rules notice. No screen asks for name, phone, email, PAN, or Aadhaar.

---

## Screen 1: Input Form (Default State)

Single scrollable screen so users can see progress clearly and submit quickly on mobile.

```text
+------------------------------------------+
|  Loan Eligibility Checker                |
|  Quick estimate using sample rules       |
|  [Lock] No name, phone, PAN, or Aadhaar  |
+------------------------------------------+
|  [Info] Estimate only - not a loan       |
|  approval. Uses dummy rules (14% p.a.).  |
+------------------------------------------+
|  Age (years) *                           |
|  [ e.g., 28                            ] |
|  Sample rule: 21 to 60 years             |
|                                          |
|  Monthly Income (Rs) *                   |
|  [ Rs | e.g., 45000                    ] |
|  Net monthly take-home income            |
|                                          |
|  Job Type *                              |
|  [ (*) Salaried  ] [ ( ) Self-Employed ] |
|                                          |
|  Current Monthly EMIs (Rs) *             |
|  [ Rs | 0 if no existing EMIs          ] |
|                                          |
|  Credit Score (Optional)                 |
|  [ e.g., 720 (300 to 900)              ] |
|  Leave blank for a provisional estimate  |
|                                          |
|  Desired Loan Amount (Rs) *              |
|  [ Rs | e.g., 200000                   ] |
|                                          |
|  Loan Tenure (months) *                  |
|  [ e.g., 24 (6 to 84 months)           ] |
|                                          |
|  [       Check Eligibility       ]       |
|  [             Reset             ]       |
+------------------------------------------+
|  [v] How this estimate works             |
|  (Collapsed by default; opens 5 rules)   |
+------------------------------------------+
```

**Figma Note (Screen 1):** Build a `390 × 844` frame using vertical Auto Layout (`padding: 20px`, `gap: 16px`). Make **Job Type** a 2-button segmented control component (selected vs. unselected variants) so it is easy to tap with a thumb. Keep **Check Eligibility** full-width (`height: 48px`) and **Reset** as a quiet secondary/text button below it.

---

## Screen 1B: Input Form (Validation Errors & Expanded Info)

Triggered when the user clicks **Check Eligibility** with missing or invalid values (or expands "How this estimate works").

```text
+------------------------------------------+
|  ... (header & notice same as Screen 1)  |
+------------------------------------------+
|  [!] Please fix 2 highlighted fields     |
|      before checking.                    |
+------------------------------------------+
|  Age (years) *                           |
|  [ 15                                  ] |  <-- Red border + focus
|  ! Enter a whole number from 18 to 80.   |
|                                          |
|  Current Monthly EMIs (Rs) *             |
|  [ -2000                               ] |  <-- Red border
|  ! Current EMIs cannot be negative.      |
|                                          |
|  ... (valid fields keep normal border)   |
+------------------------------------------+
|  [^] How this estimate works             |
|  Sample dummy rules (not real policy):   |
|  - Age: 21 to 60 years                   |
|  - Minimum monthly income: Rs 20,000     |
|  - Total EMIs: 50% of income or less     |
|  - Credit score: 650+ (if entered)       |
|  - Interest rate: 14% per year           |
|  EMI = fixed monthly repayment calculated|
|  on the remaining loan balance each month|
+------------------------------------------+
```

**Figma Note (Screen 1B):** Create an `Error` variant of your Input component (red border `#DC2626`, soft tint `#FEF2F2`, helper text below swapped to an error line with a `!` icon so color is not the only signal). Add a `Collapsed / Expanded` variant for the **How this estimate works** accordion.

---

## Screen 2A: Result Screen — Eligible (or Provisional)

Uses the same card structure for both **Eligible (Estimate)** and **Eligible — Provisional** (when Credit Score is blank).

```text
+------------------------------------------+
|  [<] Edit Inputs / Try Again             |
+------------------------------------------+
|  [Check Icon] ELIGIBLE (ESTIMATE)        |
|  *(Or: [?] ELIGIBLE - PROVISIONAL)*      |
|  Your details meet all checked sample    |
|  rules.                                  |
|  *(If Provisional: Credit score was not  |
|  checked. Below 650 fails sample rule.)* |
+------------------------------------------+
|  +-----------------+ +-----------------+ |
|  | Max Loan Amount | | Estimated EMI   | |
|  | Rs X,XX,XXX     | | Rs XX,XXX / mo  | |
|  | (at 14% p.a.)   | | (requested loan)| |
|  +-----------------+ +-----------------+ |
+------------------------------------------+
|  EMI vs. 50% Income Limit                |
|  [====Current====|====New====|  Free   ] |
|  Total EMIs: Rs XX,XXX / Limit: Rs XX,XXX|
|  (% of monthly income used)              |
+------------------------------------------+
|  Why you qualified                       |
|  [ok] Age (21 to 60)                     |
|  [ok] Income >= Rs 20,000                |
|  [ok] Credit score >= 650 (or Skipped)   |
|  [ok] Total EMIs <= 50% of income        |
+------------------------------------------+
|  [Optional warning if Age <= 60 and      |
|   Age + Tenure/12 > 60]                  |
|  [!] Loan ends after age 60. Real        |
|  lenders may ask for a shorter tenure.   |
+------------------------------------------+
|  Helpful next step                       |
|  - Keep extra monthly buffer instead of  |
|    using the full 50% EMI limit.         |
|  - (If blank score) Check your score     |
|    before applying for a real loan.      |
+------------------------------------------+
|  [Info] Estimate only - not a loan       |
|  approval. Based on sample dummy rules.  |
+------------------------------------------+
|  [       Edit Inputs / Try Again       ] |
+------------------------------------------+
```

**Figma Note (Screen 2A):** Build a `Status Banner` component with 4 variants (`Eligible`, `Provisional`, `Over Amount`, `Not Eligible`). Place the two metric cards side-by-side (`fill container`, `gap: 12px`) on mobile; stack them only below `340px`. Draw the EMI bar using 3 stacked rectangles inside a rounded frame (`height: 12px`, `clip content: ON`).

---

## Screen 2B: Result Screen — Not Eligible / Over Requested Amount

Clearly separates hard-rule failure (**Not Eligible**) from requesting too much when hard rules pass (**Not Eligible for Requested Amount**).

```text
+------------------------------------------+
|  [<] Edit Inputs / Try Again             |
+------------------------------------------+
|  [!] NOT ELIGIBLE                        |
|  *(Or: NOT ELIGIBLE FOR REQUESTED AMT)*  |
|  One or more sample rules were not met.  |
|  See all reasons and tips below.         |
+------------------------------------------+
|  +-----------------+ +-----------------+ |
|  | Max Loan Amount | | Estimated EMI   | |
|  | Rs 0 (or X,XX,X)| | Rs XX,XXX / mo  | |
|  | (based on cap)  | | (requested loan)| |
|  +-----------------+ +-----------------+ |
+------------------------------------------+
|  EMI vs. 50% Income Limit                |
|  [========Current========|==New==!]      |
|  Total EMIs: Rs XX,XXX / Limit: Rs XX,XXX|
|  (Exceeds 50% limit by Rs X,XXX/mo)      |
+------------------------------------------+
|  Why you did not qualify (ALL failures)  |
|  [x] Credit score 610 is below 650.      |
|  [x] Total EMIs exceed 50% income limit. |
|  [ok] Age 28 is within 21 to 60.         |
|  [ok] Income Rs 35,000 meets Rs 20,000.  |
+------------------------------------------+
|  How to improve                          |
|  1. Pay bills/EMIs on time and keep card |
|     usage low to lift score to 650+.     |
|  2. Lower loan amount to Rs X,XX,XXX or  |
|     try a longer tenure (up to 84 mo).   |
|  3. (Job-type tip tailored for Salaried  |
|     or Self-Employed.)                   |
+------------------------------------------+
|  [Optional warning if Age <= 60 and      |
|   Age + Tenure/12 > 60]                  |
+------------------------------------------+
|  [Info] Estimate only - not a loan       |
|  approval. Based on sample dummy rules.  |
+------------------------------------------+
|  [       Edit Inputs / Try Again       ] |
+------------------------------------------+
```

**Figma Note (Screen 2B):** Use the exact same Result Screen template as Screen 2A — just swap the `Status Banner` variant (`Over Amount` = amber `#D97706` / `#FFFBEB`; `Not Eligible` = coral-red `#DC2626` / `#FEF2F2`), show `[x]` icon rows before `[ok]` icon rows in the reasons list, and highlight the **How to improve** card with a subtle left border so it stands out immediately.

---

## Short Figma Setup Summary (Copy-Paste Ready)

| Item | Recommended Setting `[Assumption]` |
| :--- | :--- |
| **Frames** | Mobile: `390 × 844` (main design) · Desktop: `1440 × 900` (same card centered at `560–600px` wide) |
| **Spacing Grid** | `8px` base (`8 / 12 / 16 / 20 / 24px`) via Auto Layout |
| **Font** | `Inter` (or system sans-serif): Title `22px Bold`, Section `16px SemiBold`, Labels `14px Medium`, Body `14px Regular`, Helper/Disclaimer `12px Regular`, Metric numbers `20–22px Bold` |
| **Colors** | Primary: Deep Blue `#1D4ED8` · Background: Soft Slate `#F8FAFC` · Card: White `#FFFFFF` · Text: `#0F172A` / Muted `#475569` · Eligible: `#15803D` / `#F0FDF4` · Provisional / Over Amt: `#B45309` / `#FFFBEB` · Not Eligible / Error: `#B91C1C` / `#FEF2F2` |
| **Reusable Components** | `Input Field` (Default / Focus / Error), `Job Type Toggle`, `Primary & Secondary Button`, `Metric Card`, `Status Banner` (4 variants), `Disclaimer Box`, `Rules Accordion` |
| **Accessibility Check** | Pair every status color with an icon + clear label; keep touch targets `>= 44px` tall; ensure readable text contrast |
| **Simple Prototype Link** | Wire `Check Eligibility` → Result frame, and `Edit Inputs / Try Again` → Form frame (smart animate or instant) |

---

## Open Check Before Step 5

Please review the wireframes and Figma notes. Let me know any tweaks—for example:
1. Want to change any label, card order, or color choice?
2. Prefer **one single Disclaimer box** at the bottom of the Result Screen, or keep it visible near the top of the Form too (as drawn)?
3. Ready for me to build **Step 5: Working MVP as one mobile-friendly HTML file** (HTML, CSS, JavaScript)? Let me know where you want the `.html` file saved (e.g., in the artifact directory or inside a new folder).

Reply with any edits, or say **"go ahead"** for Step 5.
