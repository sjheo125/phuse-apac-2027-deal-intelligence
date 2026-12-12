# PHUSE APAC Connect 2027 — Biohealthcare Deal Intelligence Dashboard

[Open the interactive dashboard](https://sjheo125.github.io/phuse-apac-2027-deal-intelligence/)

Companion to **Five-Year Real-World Market Signal Analysis for Biohealthcare Deal Intelligence**, presented by SuJin Heo, PhD, C&R Research, at PHUSE APAC Connect 2027.

The 2021–2025 study separates **1,255 drug-rights deals** from **401 whole-company M&A deals** (1,656 deals total). Disclosed standalone upfronts total **$37.6B** (421 deals; median $31.0M); disclosed potential package values total **$363.6B** (455 deals). These financial axes are reported separately.

## Ten dashboard tabs

1. Market cycle, annual disclosure rates, and monthly count sensitivity.
2. Buyer concentration, parent-level deal networks, and repeat-buyer profiles.
3. Clinical stage, upfront valuation, contract-structure classification tree, and selection-bias checks.
4. APAC signals with explicit origin, headquarters, and broad-link denominators; China includes Hong Kong SAR and Macao SAR.
5. Modality frequency and exploratory adoption diffusion.
6. Three buyer technology groups, separate exploratory buyer behavioral personas, six non-price deal clusters, and IPW sensitivities.
7. Financial disclosure patterns, buyer reporting differences, and exploratory follow-up.
8. Separate whole-company M&A analysis (N=401 buyouts, $661.9B disclosed), 4-stage breakdown vs. licensing, and Top-16 Buy vs. Partner matrix.
9. Audit benchmarks and the searchable 1,255-deal explorer with Deal ID prefix guide and primary filing links.
10. Pre-locked 2026 forecast targets (volume and % change vs. 2025); the future validation cohort remains strictly isolated.

## Alignment with the final poster

- ADC/BsAb upfront association: +120% in the main IPW model (n=416, p=.009), attenuating to +43%–+45% when the $4B bundle or upfronts of at least $1B are excluded (p=.054–.077).
- Matched median model: +43% for Phase 3/Marketed and +21% for Phase 1–2 relative to preclinical; direct contrast p=.44.
- Regulatory pathway & territory asymmetry (Tab 3B): Oncology (N=409) transacts earlier (Phase 3/Marketed 11.2% vs. Non-Oncology 21.6%, p=.00001) and pays 2.5× higher Phase 1–2 upfronts ($66.5M vs. $27.0M, p=.020; Phase 2 cash ratio 11.6% ≈ Marketed 11.4%) due to Accelerated Approval pathways, while Global Rights drop 47.3%→26.2% in Phase 3+ (p<.00001; Global×Ph3+ interaction p=.0048). Within Global Rights alone (n=199), Phase 3+ strictly exceeds Phase 1–2 across all estimators (Global Marketed median $235M, ratio 31.2%).
- Financial denominators: 784/1,255 (62.5%) omit at least one key field; 313/1,242 (25.2%) reviewed deals disclose no monetary values; 381/929 (41.0%) financially disclosed deals have no separable standalone upfront.
- Six-cluster comparison (n=750, J=0.90): disclosed-total sample n=274, mega-deal comparison p=.113; ratio sample n=123, omnibus p=.00040 (Late Exclusive 11.5% vs. Preclinical mAb 4.7%, Holm p=.0410; vs. Preclinical Platform 2.6%, Holm p=.0017). Chart labels show overall/upfront/ratio sample sizes, including the preclinical-platform ratio sample n=9.
- Exploratory follow-up: baseline Phase 2–3 sample n=97, 19 approvals, and 16 competing events; sHR=.31, 95% CI .11–.82, p=.019. This is an association, not a causal approval-probability reduction.
- Public display labels use neutral descriptions of disclosure status. Market-cycle chart legends omit structure-rule codes; disclosure model names omit internal model codes. The poster identifier is excluded from the dashboard header.

## Data and interpretation

The dashboard is generated from the existing saved 2021–2025 analysis results. The source workbook, individual trade adjudications, and statistical estimates are not changed by display synchronization. The 2026 hold-out dataset is not published. Observed associations depend on the study's disclosure, source-coverage, selection-model, and follow-up definitions.

## Abbreviations

ADC: antibody–drug conjugate; AI: artificial intelligence; APAC: Asia-Pacific; BsAb: bispecific antibody; CI: confidence interval; HQ: headquarters; IPW: inverse probability weighting; M&A: mergers and acquisitions; SAR: special administrative region; sHR: subdistribution hazard ratio; B/M in dollar amounts: billion/million US dollars; n: analysis sample size. PHUSE is the event and professional-community name.

## Sources

- Final English and Korean PHUSE APAC Connect 2027 poster PDFs generated on 12 December 2026 (Scenario B Wave 1 consolidation, N=1,255 drug-rights + N=401 M&A), and their saved 2021–2025 analysis tables.
- Public deal sources: Korea Drug Development Fund monthly archives, Fierce, KoreaBIO, company press releases, SEC EDGAR, DART, HKEX, ASX, and EU filings. Individual links are available in the dashboard explorer.
- External context: Giglio and Micklus, *Nature Reviews Drug Discovery* (2026); EY *Firepower M&A Report 2026*; J.P. Morgan *Q4 2025 Biopharma Licensing and Venture Report*; Tang, *Nature Reviews Drug Discovery* (2025); Huang, *Nature Biotechnology* (2023); Powell and colleagues, *American Journal of Sociology* (2005).
- Statistical interpretation: Austin and Fine, *Statistics in Medicine* (2017), and the R `survival` Fine–Gray/Cox implementation documentation. The independent calculation check confirms implementation under the study's specified inputs and event definitions.
