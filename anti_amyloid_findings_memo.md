# Anti-amyloid burden-adjusted dataset findings memo

## 1. Project summary
This folder contains a small public-label-derived, burden-adjusted dataset comparing lecanemab/LEQEMBI and donanemab/KISUNLA trial evidence. It combines efficacy, ARIA risk, infusion interval, scheduled MRI monitoring, and dosing-design variables into one descriptive table for a scholarship Data Note.

## 2. Sources used
Sources used were the supplied FDA labels, ClinicalTrials.gov CSV records, the NEJM lecanemab slide deck, and the user-provided PubMed record for the JAMA donanemab TRAILBLAZER-ALZ 2 paper. The PubMed record was used for the donanemab iADRS row and the explicit 72-week dosing-period wording.

## 3. Dataset construction
The main dataset uses one row per drug/trial/endpoint. CDR-SB rows are the core comparable efficacy rows. Optional rows add clearly reported secondary endpoints. Safety, infusion, MRI, and dosing fields are repeated on endpoint rows so writers can filter by endpoint while retaining burden variables.

## 4. Key verified values
LEQEMBI Study 2 CDR-SB change was 1.21 versus 1.66 for placebo, an absolute difference of 0.45 and reported 27% slowing. KISUNLA Study 1 CDR-SB change was 1.72 versus 2.42 for placebo, an absolute difference of 0.70 and reported 29% slowing.

LEQEMBI label ARIA-E was 13% versus 2% and ARIA-H was 17% versus 9%. KISUNLA label ARIA-E was 24% versus 2% and ARIA-H was 31% versus 13%.

## 5. Derived metrics
Using scheduled dosing burdens, LEQEMBI has 0.012 CDR-SB points of absolute benefit per planned infusion, while KISUNLA has 0.039. Using scheduled MRI counts, LEQEMBI has 0.113 CDR-SB points per scheduled MRI and KISUNLA has 0.140.

ARIA-E excess per 0.1 CDR-SB benefit was 2.44 percentage points for LEQEMBI and 3.14 percentage points for KISUNLA, using rounded label values.

## 6. Main descriptive findings
The strongest supported finding is that a burden-adjusted table changes the reading frame: efficacy, ARIA, infusion frequency, MRI monitoring, and dosing design are usually reported in separate places, but combining them makes tradeoffs easier to see.

Descriptively, KISUNLA shows higher CDR-SB benefit per planned infusion than LEQEMBI in this public-label-derived dataset. Descriptively, LEQEMBI shows lower ARIA-E excess per 0.1 CDR-SB benefit than KISUNLA. These are not causal or head-to-head comparisons.

The KISUNLA modified dosing regimen reduced ARIA-E from 24.9% to 16.2%, an 8.7 percentage-point absolute reduction and 34.9% relative reduction versus the original regimen.

## 7. Limitations
This is a descriptive, hypothesis-generating dataset. It is not a head-to-head trial, not a clinical recommendation, and not proof that one drug is better overall. The analysis uses rounded label values for several safety fields and uses schedule-derived burden proxies rather than patient-level administered-dose counts.

## 8. Recommended wording for the paper
A safe wording is: Public trial labels often report efficacy, ARIA, infusion schedule, MRI monitoring, and dosing design separately; this burden-adjusted dataset combines those variables into one reusable table to support patient-burden-aware interpretation of anti-amyloid Alzheimer trial results.

## 9. Values needing manual review
The KISUNLA dosing-regimen row needs manual review because the uploaded NCT05738486 registry file identifies the dosing-regimen study, while the supplied FDA label page visibly lists Study 2 as NCT0337403. Planned infusion counts should also be treated as schedule-derived proxies, not actual administered-dose counts.
