# Anti-amyloid dataset uncertainties and missing values

## Values not verified or intentionally blank
- Donanemab iADRS relative slowing percent was not verified from the provided files or PubMed abstract, so it is blank.
- Row 3 is a dosing-regimen safety comparison rather than a placebo-controlled efficacy endpoint; treatment_change, control_change, absolute_benefit, and relative_slowing_percent are blank.
- Row 3 infusion-reaction and discontinuation comparator values were not verified for both original and modified regimens, so those columns are blank.

## Ambiguous values and conflicts
- The uploaded NCT05738486 CSV verifies a donanemab different-dosing-regimens study, but the supplied KISUNLA FDA label page lists Study 2 as NCT0337403. The dataset uses NCT05738486 for Row 3 because it is the uploaded dosing-regimen registry file, but marks the row partially verified.
- LEQEMBI trial duration is reported as 18 months; a label footnote maps Month 18 to Week 77 in Study 2. Planned infusions use 77 weeks / 2 weeks = 38.5 as a burden proxy.
- KISUNLA efficacy is measured at Week 76, but PubMed and label wording describe dosing every 4 weeks for 72 weeks. Planned infusions use 72 weeks / 4 weeks = 18.

## Assumptions used
- Scheduled MRI count equals baseline MRI plus required scheduled monitoring MRIs. LEQEMBI count is 4; KISUNLA count is 5.
- Symptom-triggered MRIs and ARIA follow-up MRIs are not included in scheduled_mri_count.
- For Row 3 only, treatment/control percent columns are repurposed as original regimen/modified regimen. They are not placebo comparisons.
- Rounded label percentages were used for the main label-derived safety fields even when the NEJM PPT or PubMed abstract provided more precise paper percentages.

## Claims to avoid
- Do not say one drug is better overall.
- Do not make a clinical recommendation.
- Do not claim causality from cross-trial comparisons.
- Do not use race, ethnicity, sex/gender, geography, income, age subgroup, APOE/genotype subgroup, or demographic fairness framing.
- Do not interpret the regimen-comparison row as a head-to-head drug comparison.
