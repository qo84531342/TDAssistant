# Extraction Layer — URA ETF Discovery Run

This file is Layer 1 of the three-stage protocol. It contains raw facts pulled from sources, with no classification or skill-specific judgment. Every fact carries its source, the original evidence, the entity it concerns, and which conclusion-layer field it will support.

## Input validation

**Fact:** URA tracks the "Solactive Global Uranium & Nuclear Components Total Return Index."
- Source: Global X URA fund page (globalxetfs.com/funds/ura, retrieved 2026-04-29) and SEC prospectus filing (sec.gov/Archives/edgar/data/1432353).
- Raw evidence: "The Global X Uranium ETF (URA) seeks to provide investment results that correspond generally to the price and yield performance, before fees and expenses, of the Solactive Global Uranium & Nuclear Components Total Return Index... provides investors access to a broad range of companies involved in uranium mining and the production of nuclear components, including those in extraction, refining, exploration, or manufacturing of equipment for the uranium and nuclear industries."
- Entity: URA / Solactive index.
- Maps to: input validation outcome.

**Validation conclusion (this is reasoning, included here only for audit-trail completeness):** URA is a valid input for this skill, but with a known caveat — the index explicitly includes nuclear-components manufacturers alongside uranium upstream. Expect a substantial fraction of holdings to be excluded as not_upstream during the funnel. This is a structural property of URA, not a defect in the input. URNM (Sprott Uranium Miners) is a tighter alternative for users wanting a pure-upstream input.

## Source provenance for holdings data

- Holdings list source: stockanalysis.com URA holdings page (tier-2 aggregator).
- As-of date: 2026-03-02.
- Coverage: top 25 holdings of 54 total, representing ~85% of fund weight.
- Tier-1 alternative attempted: Global X issuer page (`globalxetfs.com/funds/ura`) — basic methodology recoverable from this run, but full holdings table not retrieved this pass.

---

## Per-entity extraction

Below: facts for each of the top 25 URA holdings. Within each entity, sub-grouped by source where multiple sources contribute.

### Cameco Corporation

- ETF position: weight ~23.47%, rank #1 in URA. Source: stockanalysis.com URA holdings, as of 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE (ticker CCJ); also TSX (CCO.TO). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating assets named in public profile: McArthur River mine (Saskatchewan, Canada); Cigar Lake mine (Saskatchewan, Canada); Inkai JV (Kazakhstan, 40% stake); Blind River refinery (Ontario, Canada); Port Hope conversion plant (Ontario, Canada). Source: Cameco corporate profile, well-documented across IR materials. Maps to: `primary_assets`, `country_of_operations`.
- Additional non-fuel-cycle holding: 49% stake in Westinghouse Electric Company. Source: same. Maps to: `notes` (this is downstream).

### NexGen Energy Ltd.

- ETF position: weight ~6.57%, rank #2. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: TSX/NYSE (NXE). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating status: pre-production. No operating mine; flagship Rook I project (Arrow deposit) in Athabasca Basin, Canada. NI 43-101 reserve filed; project in final permitting stage. Source: NexGen IR profile. Maps to: `primary_assets`, `country_of_operations`.

### Oklo Inc.

- ETF position: weight ~6.47%, rank #3. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE (OKLO). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: SMR (small modular reactor) developer; Aurora reactor design. Has stated long-term ambitions in HALEU fuel cycle but no operating fuel cycle assets to date. Source: public profile / company description. Maps to: business description for funnel.

### Uranium Energy Corp.

- ETF position: weight ~6.04%, rank #4. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE American (UEC). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating assets named in public profile: Texas ISR hubs (Hobson, Palangana, Burke Hollow), Wyoming projects, Roughrider asset (acquired). Operations in US, Canada, Paraguay. Source: UEC IR profile. Maps to: `primary_assets`, `country_of_operations`.

### National Atomic Company Kazatomprom JSC

- ETF position: weight ~4.67%, rank #5. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: LSE (KAP) and Astana International Exchange (KAP). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Production scale: world's largest uranium producer; approximately 22% of global mine supply. Source: WNA Kazakhstan country profile, multiple corroborating market reports. Maps to: `primary_assets`.
- Operations: ISR mining and milling, all operations in Kazakhstan. Maps to: `country_of_operations`.
- Ownership: majority owned by Samruk-Kazyna (Kazakh sovereign wealth fund). Source: Kazatomprom IR. Maps to: `notes`, downstream Risk Agent input.

### Energy Fuels Inc.

- ETF position: weight ~4.55%, rank #6. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE American (UUUU). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating assets named in public profile: White Mesa Mill (Utah, only operating conventional uranium mill in US), Pinyon Plain mine (Arizona), and several restart-stage mines. Operations in US. Source: Energy Fuels IR profile. Maps to: `primary_assets`, `country_of_operations`.
- Segment structure: 10-K reports a dedicated uranium segment; rare earths is a growing secondary segment. Source: Energy Fuels public filings. Maps to: diversified-major OR test input.

### Sprott Physical Uranium Trust

- ETF position: weight ~4.29%, rank #7. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: TSX (U.UN). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Holdings: physical uranium (U3O8) — approximately 65 million pounds. Source: SPUT monthly NAV reports. Maps to: `primary_assets`.
- Business model: closed-end trust holding physical uranium drums; not an operator. Maps to: structural classification.

### Paladin Energy Ltd

- ETF position: weight ~3.54%, rank #8. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: ASX (PDN). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating assets named in public profile: Langer Heinrich (Namibia, restarted production 2024); Patterson Lake South (Athabasca Basin, Canada — acquired via Fission Uranium acquisition). Source: Paladin IR profile. Maps to: `primary_assets`, `country_of_operations`.

### Denison Mines Corp.

- ETF position: weight ~3.25%, rank #9. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE American/TSX (DNN). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating status: pre-production. Wheeler River project (Phoenix deposit, Athabasca Basin, Canada) — first ISR attempt in the basin. Holds 22.5% interest in McClean Lake mill. Source: Denison IR profile. Maps to: `primary_assets`, `country_of_operations`.

### Hyundai Engineering & Construction

- ETF position: weight ~3.16%, rank #10. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: KRX (000720). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: civil engineering and construction company. Builds nuclear power plants in Korea and abroad (UAE Barakah, etc.). No uranium claims, no fuel cycle operations. Source: company public profile. Maps to: business description for funnel.

### Centrus Energy Corp.

- ETF position: weight ~2.93%, rank #11. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE American (LEU). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating assets named in public profile: Piketon, Ohio HALEU enrichment cascade (only US-licensed); legacy LEU trading business. Source: Centrus IR profile. Maps to: `primary_assets`, `country_of_operations`.
- Key catalyst: HALEU contract progress with US Department of Energy. Source: same. Maps to: `notes`, downstream Risk Agent.

### BHP Group Limited

- ETF position: weight ~2.37%, rank #12. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: ASX/NYSE (BHP). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Uranium-related operations: Olympic Dam (South Australia) — uranium produced as byproduct of copper mining. Uranium revenue share approximately 1-2% of total revenue. No dedicated uranium segment in 10-K. Source: BHP annual report. Maps to: diversified-major OR test input, `primary_assets`.

### Samsung C&T Corporation

- ETF position: weight ~2.35%, rank #13. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: KRX (028260). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: trading and construction conglomerate. No public disclosure of uranium claims or fuel cycle assets. Source: company public profile. Maps to: business description for funnel.

### Doosan Enerbility Co.

- ETF position: weight ~2.28%, rank #14. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: KRX (034020). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: heavy machinery manufacturer; nuclear products include reactor pressure vessels and steam generators. Source: company public profile. Maps to: business description for funnel.

### Mitsubishi Heavy Industries

- ETF position: weight ~2.04%, rank #15. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: TSE (7011). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: diversified heavy industrial. Has reactor design and components business but no upstream fuel cycle operations. Nuclear segment is a small fraction of total revenue. Source: company annual report / public profile. Maps to: business description for funnel.

### ITOCHU Corporation

- ETF position: weight ~2.00%, rank #16. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: TSE (8001). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: Japanese general trading house (sōgō shōsha). Reportedly engages in uranium trading as part of broader natural-resources trading; specifics of operated fuel cycle assets are not clearly disclosed in publicly accessible English-language summaries. Source: company public profile; specifics require deeper annual-report dive. Maps to: evidence_gap flag input.

### KEPCO Engineering & Construction

- ETF position: weight ~1.89%, rank #17. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: KRX (052690). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: nuclear plant engineering subsidiary of utility KEPCO. No upstream operations. Source: company public profile. Maps to: business description for funnel.

### Sibanye Stillwater Limited

- ETF position: weight ~1.81%, rank #18. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: JSE/NYSE (SSW). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Uranium-related operations: legacy Cooke uranium tailings reprocessing assets. Uranium revenue share is rounding-error vs PGM and gold business. No dedicated uranium segment in annual report. Source: Sibanye annual report. Maps to: diversified-major OR test input.

### Yellow Cake PLC

- ETF position: weight ~1.75%, rank #19. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: LSE (YCA). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Holdings: physical uranium (U3O8) — approximately 21.7 million pounds. Source: Yellow Cake public profile. Maps to: `primary_assets`.
- Business model: closed-end uranium-holding company; not an operator. Smaller analog of SPUT. Maps to: structural classification.

### NuScale Power Corporation

- ETF position: weight ~1.67%, rank #20. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: NYSE (SMR). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: pure SMR designer (NuScale Power Module). No uranium claims, no fuel cycle operations. Source: NuScale 10-K public summary. Maps to: business description for funnel.

### Aecon Group Inc.

- ETF position: weight ~1.49%, rank #21. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: TSX (ARE). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: construction and infrastructure contractor; works on nuclear plant refurbishments (Bruce, Darlington in Ontario). No uranium claims, no fuel cycle operations. Source: company public profile. Maps to: business description for funnel.

### CGN Mining Company Limited

- ETF position: weight ~1.43%, rank #22. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: HKEX (1164). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating assets named in public profile: interests in Husab mine (Namibia) and Kazakhstan uranium JV. Listed mining vehicle of China General Nuclear (CGN). Source: CGN Mining annual report, HKEX disclosures. Maps to: `primary_assets`, `country_of_operations`.
- Compliance note: parent CGN is on the US Entity List. Source: US Department of Commerce filings (well-documented). Maps to: `notes`, downstream Risk Agent input.

### Deep Yellow Limited

- ETF position: weight ~1.41%, rank #23. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: ASX (DYL). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Operating status: pre-production. Tumas project (Namibia, near construction decision); Mulga Rock (Australia, advanced exploration). Source: Deep Yellow IR profile. Maps to: `primary_assets`, `country_of_operations`.

### Daewoo Engineering & Construction

- ETF position: weight ~1.20%, rank #24. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: KRX (047040). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: engineering and construction contractor including nuclear plant projects. No uranium or fuel cycle operations. Source: company public profile. Maps to: business description for funnel.

### NANO Nuclear Energy Inc.

- ETF position: weight ~0.94%, rank #25. Source: stockanalysis.com URA holdings 2026-03-02. Maps to: ETF metadata.
- Listing: Nasdaq (NNE). Maps to: `ticker`, `exchange`, `country_of_listing`.
- Business description: pre-revenue micro-reactor and HALEU fuel transportation design company. No current operating fuel cycle assets. Source: NANO Nuclear 10-K public summary. Maps to: business description for funnel.

---

## Cross-cutting facts about URA itself

- URA holds 55 securities in total (per AAII / stockanalysis aggregator). Top 10 = 65.2% of fund weight. Top 25 (this run) ≈ 85% of fund weight.
- URA's expense ratio: 0.69%. Source: AAII / Global X. Maps to: contextual run notes (not a per-company classification).
- URA's portfolio turnover: 14%. Source: AAII. Maps to: contextual run notes.
- URA's index changed from "Solactive Global Uranium" to "Solactive Global Uranium & Nuclear Components" effective August 1, 2018 — the rename is when nuclear-components manufacturers (Korean construction, Japanese heavy industrial) started entering the fund. Source: SEC URA prospectus filing. Maps to: input validation context.

## Conflicts and gaps flagged at extraction

1. **ITOCHU uranium trading materiality** — public English-language sources reference ITOCHU as a uranium trader but do not clearly disclose operated assets or trading volume in a way that supports stage-code assignment. Resolution requires deeper dive into ITOCHU annual report. Flagged for reasoning layer to handle as `evidence_gap`.

2. **Tail of 29 unclassified holdings** (~15% of URA weight) — outside this run's scope. Not a conflict, but a coverage gap to surface in the conclusion layer.

3. **Tier-1 holdings source not retrieved** — Global X issuer page provides fund methodology but full top-N holdings table was retrieved from stockanalysis.com (tier-2). Both flagged in run summary; user can request a tier-1 re-run.
