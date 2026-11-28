# PRASASTI — replication materials, Round 3

Manuscript: *A Design Science Research Approach for Developing an Integrated Information Technology Strategic Planning Framework* (ID 20263535). Candidate manuscript revision 3.2; workbook V2.1.

This repository supports checking expert-based conceptual evaluation, not organizational implementation. The public repository root is https://github.com/bambangsuhartono/Round3-Inass. The following is the intended release inventory; upload and verify each file before claiming availability.

## Intended release inventory

- `Replication_Packages/PRASASTI_Master_Research_Workbook_Round3_V2.1.xlsx`
- Original questionnaires and rating instructions for EV (35 items), CA (40 items), QC (9 criteria × 4 framework descriptions); de-identified only.
- Data dictionary, eligibility criteria and anonymized selection documentation, benchmark agreement record, analysis procedures and software versions.
- `Supplementary/PRASASTI_Supplementary_Materials_Rev2.9.docx` — Tables S1–S2, conceptual design mappings.

## Reproduction instructions

Open the workbook in Excel and recalculate. Do not alter raw ratings. The three instruments are analyzed separately; local identifiers must not be used to infer cross-instrument identity links.

| Manuscript | Worksheets | Calculation |
|---|---|---|
| Table 6 | Profile, EV Selection | 19 retained out of 30; category counts and proportions |
| Table 7 | EV Raw, EV Aspects, EV Statistics, EV Reliability | Seven respondent aspect means; endorsement threshold >=4, p=count/19, recoded ratio=2p−1, mean p; descriptive Aiken V=(mean−1)/4; inclusive IQR; alpha on 33 complete items |
| Table 8 and Fig. 3 | CA Raw, CA Items, CA Dimensions | Original 760 ratings, sum/max ×100; 2709/3800=71.28947%; gap=85−score |
| Tables 9–10 | QC Raw, QC Means, QC Normalized | Means from 19 ratings per criterion; sum nine unrounded means /45 ×100 |
| Table 11 | QC Paired Data, QC Tests | Respondent-level means across nine criteria, paired differences, two-sided t tests, Bonferroni min(3p,1); unadjusted two-sided 95% CI using t critical 2.100922 (df=18); Shapiro–Wilk and Wilcoxon normal approximation without continuity correction |
| Table 12 | CA Sensitivity, CA Weight Sensitivity | Benchmarks 80/85/90%; hypothetical double-risk and double-performance weights, normalized to sum to one |

EV items 34–35 each have 10 valid responses; exclude them from complete-item alpha and the seventh aspect composite. No imputation. Agreement-scale endorsement summaries are descriptive proxies, not conventional Lawshe CVR or item-level CVI. No separate Delphi Round 2 or Kendall W result is asserted. Round only at presentation.

## Assessment and interpretation

Authors report purposive recruitment, 11 exclusions for insufficient expertise, the same 19 experts across instruments, individual completion, no developer assessors, identical materials, comparable framework coverage, no directed scores, no known assessor–developer conflicts, and prior expert agreement on the descriptive 85% benchmark. Presentation order was fixed; visibility of others’ responses, anonymity, and blinding are not established. Detailed eligibility and benchmark agreement records remain to be verified. The 85% reference is not a maturity or capability threshold. No organizational implementation is claimed. The post-evaluation worked example is hypothetical.

## Release safeguards

Authors report permission for de-identified data sharing. Review disclosure risk, especially small expert categories and source row identifiers, before publication. Do not release identifiable survey exports, correspondence, reviewer comments or confidential manuscripts. Verify the uploaded workbook, instructions and supplementary files can be downloaded without authentication. Record the release commit hash and software versions; do not claim a complete public package until all files are checked. Contact the corresponding author for permissible additional documentation.

## Revision 3.2 statistical correction
The earlier cached TINV outputs understated the 95% confidence intervals. The V2.1 workbook uses a documented SciPy 1.17.0 critical value (2.1009220402410382, df=18, alpha=.05) with a parameter guard. The corrected intervals are 1.158–1.521, 0.844–1.156 and 0.590–0.895. The Shapiro–Wilk and Wilcoxon cells are recorded SciPy outputs; they must be recomputed if raw ratings change.
