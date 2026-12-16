# PHUSE APAC Connect 2027 — Biohealthcare Deal Intelligence Dashboard

[Open the interactive dashboard](https://sjheo125.github.io/phuse-apac-2027-deal-intelligence/)

Companion to **Five-Year Real-World Market Signal Analysis for Biohealthcare Deal Intelligence**, presented by SuJin Heo, PhD, C&R Research, at PHUSE APAC Connect 2027.

The 2021–2025 study separates **1,416 drug-rights deals** from **423 whole-company M&A deals** (1,839 deals total). Disclosed standalone upfronts total **$37.8B** (452 deals; median $30.0M); disclosed potential package values total **$373.1B** (491 deals). These financial axes are reported separately.

## Ten dashboard tabs

1. Market cycle, annual disclosure rates, and monthly count sensitivity.
2. Buyer concentration, parent-level deal networks, and repeat-buyer profiles.
3. Clinical stage, upfront valuation, regulatory pathway & territory asymmetry (3B, incl. S0–S4 & Task 4 PoC), contract-structure tree, and selection-bias checks.
4. APAC signals with explicit origin, headquarters, and broad-link denominators; China includes Hong Kong SAR and Macao SAR.
5. Modality frequency and exploratory adoption diffusion.
6. Interactive clickable buyer technology groups (n=46), two-sided brokerage & HITS hub shift, buyer behavioral personas (PCA + heatmap), four non-price deal clusters (n=792, J=0.894), and IPW sensitivities.
7. Separate whole-company M&A analysis (N=423 buyouts, $662.0B disclosed), 4-stage breakdown vs. licensing (n=143 stage-reported), channel-stratified medians, and Top-16 Buy vs. Partner matrix.
8. Financial disclosure patterns, buyer reporting differences, and expanded longitudinal follow-up (n=385).
9. Audit benchmarks and the searchable 1,416-deal explorer with Deal ID prefix guide (incl. `CDH-*` DART/HKEX filings) and primary filing links.
10. Interactive Company Lookup across all 1,986 parent-standardized companies (drug-rights + M&A combined), with objective Top-21 (`≥15` drug-rights Buyer+Seller role appearances) quick picks and direct filing links.

## Alignment with the final poster

- ADC/BsAb upfront association: +135% in the main IPW model (n=439, p=.008), attenuating to +47%–+49% when the $4B bundle or upfronts of at least $1B are excluded (p=.027–.036).
- Regulatory & territory stratification (Tab 3B): Pooled stage patterns varied by oncology status and territory scope—Oncology (N=442) transacts earlier (Phase 3/Marketed 12.0% vs. Non-Oncology 24.1%, p<.0001) and pays 2.7× higher Phase 1–2 upfronts ($66.5M vs. $25.0M, p=.010; Phase 2 cash ratio 11.6% ≈ Marketed 11.4%; expedited pathways are a plausible explanation to be tested with pathway-level data), while Global Rights drop 44.5%→21.2% in Phase 3+ (p<.0001; Global×Ph3+ interaction IPW +142.2% p=.012, IPW-WLS +189.8% p=.004). Within Global Rights alone (n=203), Phase 3+ strictly exceeds Phase 1–2 across all estimators (Global Marketed median $235M, ratio 31.2%). Excluding regional marketed deals (S3, n=391) flips unadjusted medians monotonically to Phase 1–2 $34M < Phase 3+ $45M.
- Financial denominators: 904/1,416 (63.8%) omit at least one key field; 396/1,409 (28.1%) reviewed deals disclose no monetary values (excluding 7 unreviewed blanks); 404/1,013 (39.9%) financially disclosed deals have no separable standalone upfront.
- Four-cluster comparison (n=792, Mean J=0.894, Min J=0.839): disclosed-total sample n=280, mega-deal comparison p=.930; ratio sample n=126, omnibus p<.0001 (Late Exclusive 10.9% vs. Preclinical Global 4.6%, Holm p=.0005; vs. Preclinical Platform 2.9%, n=10).
- Expanded longitudinal follow-up (n=385: pilot 232 + Ph 2–3 153 with 22 primary-verified key events; A=196, B=111, C=68, unreviewed=10; exploratory unadjusted): Transparent upfront deals (A) showed higher observed major-agency approvals (18.6% [36/194] vs. 7.5% [5/67] in blackout C, OR=2.83, Fisher p=.033; overall A/B/C χ² p=.065) and objective stage advancement/approval (39.5% [66/167] vs. 21.2% [11/52], OR=2.44, Fisher p=.019; overall A/B/C χ² p=.018). Among ≤2023 eligible deals (n=186 in A/B/C), suspected silent attrition after primary-source flag correction was 31.6% (12/38) in C vs. 14.9% (15/101) in A (OR=2.65, Fisher p=.032; B=8.5% [4/47]). Baseline Ph 2–3 Fine–Gray competing-risks check (n=97): sHR=.31, 95% CI .11–.82, p=.019 (observational, non-causal).
- Public display labels use neutral descriptions of disclosure status. Market-cycle chart legends omit structure-rule codes; disclosure model names omit internal model codes. The poster identifier is excluded from the dashboard header.

## Data and interpretation

The dashboard is generated from the existing saved 2021–2025 analysis results. The source workbook, individual trade adjudications, and statistical estimates are not changed by display synchronization. The 2026 hold-out dataset is not published. Observed associations depend on the study's disclosure, source-coverage, selection-model, and follow-up definitions.

## Abbreviations

ADC: antibody–drug conjugate; AI: artificial intelligence; APAC: Asia-Pacific; BsAb: bispecific antibody; CI: confidence interval; HQ: headquarters; IPW: inverse probability weighting; M&A: mergers and acquisitions; SAR: special administrative region; sHR: subdistribution hazard ratio; B/M in dollar amounts: billion/million US dollars; n: analysis sample size. PHUSE is the event and professional-community name.

## Sources

- Final English and Korean PHUSE APAC Connect 2027 poster PDFs generated on 16 December 2026 (Scenario B Wave 2 final consolidation, N=1,416 drug-rights + N=423 M&A = 1,839 deals), and their saved 2021–2025 analysis tables.
- Public deal sources: Korea Drug Development Fund monthly archives, Fierce, KoreaBIO, company press releases, SEC EDGAR, DART, HKEX, ASX, and EU filings. Individual links are available in the dashboard explorer.
- External context: Giglio and Micklus, *Nature Reviews Drug Discovery* (2026); EY *Firepower M&A Report 2026*; J.P. Morgan *Q4 2025 Biopharma Licensing and Venture Report*; Tang, *Nature Reviews Drug Discovery* (2025); Huang, *Nature Biotechnology* (2023); Powell and colleagues, *American Journal of Sociology* (2005).
- Statistical interpretation: Austin and Fine, *Statistics in Medicine* (2017), and the R `survival` Fine–Gray/Cox implementation documentation. The independent calculation check confirms implementation under the study's specified inputs and event definitions.
