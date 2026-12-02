# PHUSE APAC Connect 2027 — Biohealthcare Deal Intelligence Dashboard

Interactive **9-tab** companion dashboard for the PHUSE APAC Connect 2027 poster presentation:

> **Five-Year Real-World Market Signal Analysis for Biohealthcare Deal Intelligence**  
> **Presenter:** SuJin Heo, PhD (C&R Research)  
> **Event:** PHUSE APAC Connect 2027 (28–30 January 2027, Bengaluru, India)  
> **Live Interactive Dashboard:** https://sjheo125.github.io/phuse-apac-2027-deal-intelligence/  
> **Data Source:** Consolidated Read-Only Master Workbook (`2026-12-02`, SHA-256 `63e7bf52…aa6e`, Primary `N=947`, M&A separate `N=336`)

## Dashboard Modules (9 Tabs)
1. **Market Cycle & Activity Trends (2021–2025):** Monthly deal counts, Negative Binomial GLM overdispersion modeling across the `2022-02` source transition (`Fierce/BioSpectator → KDDF`), rising median upfronts (`$28.8M → $45.0M`, peaking `$48.0M` in 2024), and strictly separated Upfront (`31.3%`, `$30.8B`) / Initial (`54.6%`) / Total (`30.8%`, `$282.1B`) / M&A (`n=336`) financial axes.
2. **Buyer Concentration, Deal Network & RFM:** Standardized parent-group normalization (`1,041` entities, `934` directed links), CR5 concentration rise (`16.1% → 25.9%`), 25 Sustained Power Acquirers (`44.8%` of deals, `$80M` vs. `$16M` median upfront), and platform seller hubs.
3. **Evidence Maturity & Valuation Drivers:** Non-circular Decision Tree (`n=818`, `100/100` bootstrap stage split), Log-link Gamma GLM (`n=293`, buyer-clustered SE), log-OLS / Median Quantile sensitivities, and disclosure selection-bias diagnostics.
4. **APAC Signals & "Definitions Matter":** Three-tier transparent location rules (Tier 1 Strict Origin Floor `≥3.0%` [11/100 proof] → Tier 2 Mapped Seller HQ `14.0%` [`102/727`, peaking `31.6%` in 2024, KDDF `OR=1.66/yr, p<.0001`] → Tier 3 Broad Link `20.8%`), cross-border flow matrix (zero geographic maps), and Korea-linked breakdown (`102` deals, `60` outbound).
5. **Technology Clusters & Modality Diffusion:** 12-modality × 8-TA landscape and Bass adoption diffusion diagnostics (ADC `60` buyers `q/p=4.26`, Bispecific/TCE KDDF `q/p=6.94`, RNA, Cell/Gene).
6. **Data Quality Audit & Interactive Deal Explorer:** Primary filing date verification (`97.3%`), verified clinical stage (`81.0%`; wide `96.8%`), mapped Seller HQ (`76.8%`), external benchmarks (NRDD, Tang 2025), AI blind re-audit (`n=64`), and searchable 947-deal explorer with primary source links.
7. **Pre-Locked NRDD 2026 Forecast Showcase:** SHA-256 pre-locked forecast (`18 Oct 2026`; zero 2026 hold-out leakage) awaiting live scoring upon January 2027 NRDD publication.
8. **Advanced Network, Non-Circular Archetypes & IPW Correction:** Bipartite Louvain technology competition camps (`Q=0.122, p=0.003`), 70 two-sided brokers & regional HITS hub evolution (China* `4.5%→11.3%`, Korea `0.1%→7.0%`), `k=3` buyer personas (`J=0.758`), large-sample non-circular MCA–K-Means archetypes (`n=631`, zero financial inputs, `Mean J=0.856, Min J=0.796`, upfront ratio `p=0.0037`), and Two-Stage IPW selection-corrected Gamma GLM (`Stage 1 AUC=0.769`, `ESS=187.0/293`).
9. **Strategic Non-Disclosure, Corporate Disclosure DNA & Opacity Mechanics (NEW):** Separates confirmed strategic non-disclosure (`561/947`) from unreviewed blanks (`n=86`), quantifies 6 financial disclosure regimes (`43.3%` of financial deals obscure pure upfront via `22.1%` Biobucks-Only or `21.2%` Bundled Initial), demonstrates Corporate Disclosure DNA heterogeneity across Top-15 pharma buyers (`χ²=37.46, p=0.0006`), and proves commercial-term secrecy bundling (`OR 4.2–7.3`) vs. complete independence of stealth targets (`n=52`, `OR 0.93–1.00, p=1.00`).

## Governance & Neutral Location Method Note (Appendix G)
- **Read-Only Single-Workbook Master & Zero Leakage:** Underlying source workbooks and the 2026 hold-out validation dataset are strictly isolated and excluded from this public dashboard repository.
- **Location Nomenclature:** Asset origin = location of the originating R&D organization; company HQ = principal office reported at announcement (supplemented by consolidated `Company master` sheet for wide-layer sensitivity). Hong Kong SAR and Macao SAR are included in China; all other Asia-Pacific locations are grouped as Other Asia-Pacific. Groupings are for analytical purposes only; no geographic maps are used.
