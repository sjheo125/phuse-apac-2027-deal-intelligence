# PHUSE APAC Connect 2027 — Biohealthcare Deal Intelligence Dashboard

[Open the interactive dashboard](https://sjheo125.github.io/phuse-apac-2027-deal-intelligence/)

Companion to **Five-Year Real-World Market Signal Analysis for Biohealthcare Deal Intelligence**, presented by SuJin Heo, PhD, C&R Research, at PHUSE APAC Connect 2027.

The 2021–2025 study separates **1,023 drug-rights deals** from **365 whole-company M&A deals**. Disclosed standalone upfronts total **$33.8B** (347 deals); disclosed potential package values total **$305.2B** (345 deals). These financial axes are reported separately.

## Ten dashboard tabs

1. Market cycle, annual disclosure rates, and monthly count sensitivity.
2. Buyer concentration, parent-level deal networks, and repeat-buyer profiles.
3. Clinical stage, upfront valuation, contract-structure classification tree, and selection-bias checks.
4. APAC signals with explicit origin, headquarters, and broad-link denominators; China includes Hong Kong SAR and Macao SAR.
5. Modality frequency and exploratory adoption diffusion.
6. Three buyer technology groups, separate exploratory buyer behavioral personas, four non-price deal clusters, and IPW sensitivities.
7. Financial disclosure patterns, buyer reporting differences, and exploratory follow-up.
8. Separate whole-company M&A analysis (N=365 buyouts, $656.1B disclosed), 4-stage breakdown vs. licensing, and Top-16 Buy vs. Partner matrix.
9. Audit benchmarks and the searchable 1,023-deal explorer with Deal ID prefix guide and primary filing links.
10. Pre-locked 2026 forecast targets (volume and % change vs. 2025); the future validation cohort remains strictly isolated.

## Alignment with the final poster

- ADC/BsAb upfront association: +107% in the main IPW model, attenuating to +41%–+43% when the $4B bundle or upfronts of at least $1B are excluded (p=.051–.070).
- Matched median model: +82% for Phase 3/Marketed and +61% for Phase 1–2 relative to preclinical; direct contrast p=.64.
- Financial denominators: 582/1,023 omit at least one key field; 198/937 reviewed deals disclose no monetary values; 303/739 financially disclosed deals have no separable standalone upfront.
- Four-cluster comparison: disclosed-total sample n=244, mega-deal comparison p=.80856; ratio sample n=112, omnibus p=.00147. Chart labels show overall/upfront/ratio sample sizes, including the preclinical-platform ratio sample n=5.
- Exploratory follow-up: baseline Phase 2–3 sample n=97, 19 approvals, and 16 competing events; sHR=.31, 95% CI .11–.82, p=.019. This is an association, not a causal approval-probability reduction.
- Public display labels use neutral descriptions of disclosure status. Market-cycle chart legends omit structure-rule codes; disclosure model names omit internal model codes. The poster identifier is excluded from the dashboard header.

## Data and interpretation

The dashboard is generated from the existing saved 2021–2025 analysis results. The source workbook, individual trade adjudications, and statistical estimates are not changed by display synchronization. The 2026 hold-out dataset is not published. Observed associations depend on the study's disclosure, source-coverage, selection-model, and follow-up definitions.

## Abbreviations

ADC: antibody–drug conjugate; AI: artificial intelligence; APAC: Asia-Pacific; BsAb: bispecific antibody; CI: confidence interval; HQ: headquarters; IPW: inverse probability weighting; M&A: mergers and acquisitions; SAR: special administrative region; sHR: subdistribution hazard ratio; B/M in dollar amounts: billion/million US dollars; n: analysis sample size. PHUSE is the event and professional-community name.

## Sources

- Final English and Korean PHUSE APAC Connect 2027 poster PDFs generated on 3 December 2026, and their existing saved 2021–2025 analysis tables.
- Public deal sources: Korea Drug Development Fund monthly archives, Fierce, KoreaBIO, company press releases, SEC EDGAR, DART, and HKEX filings. Individual links are available in the dashboard explorer.
- External context: Giglio and Micklus, *Nature Reviews Drug Discovery* (2026); EY *Firepower M&A Report 2026*; J.P. Morgan *Q4 2025 Biopharma Licensing and Venture Report*; Tang, *Nature Reviews Drug Discovery* (2025); Huang, *Nature Biotechnology* (2023); Powell and colleagues, *American Journal of Sociology* (2005).
- Statistical interpretation: Austin and Fine, *Statistics in Medicine* (2017), and the R `survival` Fine–Gray/Cox implementation documentation. The independent calculation check confirms implementation under the study's specified inputs and event definitions.
