# D. Operating and regulatory environment (Nigeria) — research notes

Run date: 2026-12-02. Worker: section D, verification pass. This file replaces the earlier snippet-only version.

## Evidence status

- Every source in the Sources table was opened in this run (curl with a browser user-agent, `pdftotext` for PDFs, or Playwright for Cloudflare-protected pages). All 94 excerpts were string-matched by script against the fetched text after whitespace normalisation (PDF line breaks and margin notes collapse to single spaces).
- Tags: **[VERIFIED]** = primary source read, or two independent sources read. **[SINGLE-SOURCE]** = one secondary source read. Syndicated copies of the same article or the same press statement count as one source.
- Entity rule: "MRS" is disambiguated as each source states it. Sources use at least five names (MRS Oil Nigeria Plc, MRS Holdings Ltd, MRS Africa Holdings, MRS Energy Limited, "MRS Oil"). They are not interchangeable.
- Sources older than 24 months (before December 2024) are marked *stale*.

---

## 1. Findings

### D1. Tanker tracking and safety rules

**No tracking or e-seal mandate found**

- **[DATA UNAVAILABLE — no mandate found]** No Nigerian rule requiring GPS trackers, telematics or electronic seals on petroleum road tankers was found. Documents read to reach this:
  1. Midstream and Downstream Petroleum Safety Regulations 2023, S.I. 33 of 2023, full gazette text (D-1). The words "track", "seal", "GPS", "telematic", "colour", "anti-spill", "litre" and "speed limit" do not occur anywhere in it.
  2. Petroleum Measurement Regulations 2023, S.I. 4 of 2023 (D-2). Same terms absent. This PDF is a scanned image read through OCR, so absence is weaker evidence here.
  3. Seven press reports of the February 2025 NMDPRA stakeholder resolutions and their follow-up (D-3 to D-10, D-13). None lists a tracking or seal requirement.
  4. FRSC material on speed limiters, RTSSS and Safe-To-Load (D-14 to D-18).
  5. One web search for an NMDPRA tracking or e-seal rule, which returned only Mexican and Kenyan rules.
  - Not read: any NMDPRA guideline, circular or the "10-page checklist" itself. The NMDPRA website is a script-driven app and no such document was reachable. A requirement inside a guideline or depot checklist cannot be excluded.
- **[VERIFIED]** What the 2023 Safety Regulations do require for road haulage (reg. 25): bulk road vehicles certified fit for purpose and approved by the Authority, inspected and maintained to the Authority's requirements, inspection records kept, and standard operating procedures for loading, transport and offloading (D-1a, D-1b).
- **[VERIFIED]** The same regulations require electrical apparatus to meet intrinsically-safe or explosion-proof codes, and communication apparatus used in a dangerous area to be certified intrinsically safe (D-1c). This is a general duty on all midstream and downstream operations. The text does not say how it applies to devices fitted on a tanker.
- **[INFERRED]** Trackers, sensors, cameras and e-seals mounted on or near tank compartments and loading points should be specified as hazardous-area certified. Reasoning: D-1c applies to "a dangerous area" and a tanker at a gantry is plausibly one; the regulation gives no exemption. Which zones and which standard NMDPRA accepts is a question for NMDPRA or MRS.
- **[SINGLE-SOURCE, stale]** A state-run product-tracking scheme existed on paper: a 2022 report says the Federal Executive Council approved N17 billion in August 2018 for the Petroleum Equalisation Fund to monitor and track refined products, and that a lawyer demanded NMDPRA explain the lack of visible results (D-20). Current status not found.
- **[VERIFIED — comparator, not Nigeria]** Ghana's L.I. 2251 (2016) provides for Authority-approved tracking devices on each bulk road vehicle (D-19).

**60,000-litre ban and 45,000-litre cap**

- **[VERIFIED]** On 19 February 2025 NMDPRA announced that from 1 March 2025 trucks above 60,000 litres would not be allowed to load at any depot (D-4, D-5; also D-3).
- **[VERIFIED]** NMDPRA said the cap would fall to 45,000 litres by Q4 2025 (D-5, D-8; also D-7, D-12).
- **[SINGLE-SOURCE]** Enforcement of the 60,000-litre ban was contested. Ten days after the start date, operators were reported still loading 60,000-litre tankers and claiming a six-month deferral with no official document (D-9).
- **[SINGLE-SOURCE]** IPMAN Western Zone said tankers would stop loading above 45,000 litres from 1 October 2025 (D-13b).
- **[VERIFIED]** Dangote refinery told customers the maximum truck loading capacity would be 45,000 litres from 1 November 2025, citing an NMDPRA directive, and required trucks to be calibrated with a valid chart (D-11; same circular quoted in D-12). Drivers told one paper that owners' compliance had been slow (D-12).
- **Conflicts between sources, unresolved:** BusinessDay says the 60,000-litre enforcement "commenced in March 2024" (D-6), which conflicts with every other source and is probably a typo for 2025. Daily Trust's opening lines say the 60,000-litre ban had been rescinded and would start in September, while the same article quotes NMDPRA saying it started on 1 March (D-8).
- **[DATA UNAVAILABLE]** Status of the 45,000-litre cap in 2026 (enforced at all depots, deferred, or enforced only at Dangote). No NMDPRA primary text for either limit was found. Tried: search "NMDPRA 45,000 litres truck limit 2026 enforcement tanker loading"; the NMDPRA home page (only competition-regulation news shown).

**February 2025 ten-point resolutions**

- **[VERIFIED]** A stakeholder technical committee met on 19 February 2025 and worked on "about 10 resolutions" (D-3); NMDPRA later called it a 10-point resolution adopted by a 13-institution committee (D-7).
- Measures named in sources read:
  - 60,000-litre limit, then 45,000 litres (above).
  - **[VERIFIED]** A pre-loading "Safe Load" check using a 10-page checklist covering truck roadworthiness and driver fitness, from 1 March 2025 (D-7b; D-6).
  - **[SINGLE-SOURCE]** Operators required to colour-code and brand trucks "to improve traceability" (D-6a). The identical sentence appears in Leadership, which looks like the same copy.
  - **[VERIFIED]** Anti-spill equipment: "anti-spill kits" on all trucks (D-6b); only trucks with anti-spill devices allowed to load (D-10); "spill-proof safety covers" (D-13).
  - **[SINGLE-SOURCE]** A 6am–6pm driving window, stated by a PTD-NUPENG zonal chairman, not by NMDPRA (D-6c).
- **[DATA UNAVAILABLE]** The full list of the ten resolutions. No source read lists all ten. None of the measures named concerns trackers or seals.

**FRSC**

- **[VERIFIED]** Speed limiters: an FRSC presentation cites FRSC (Establishment) Act 2007 s.10(3)(m) and National Road Traffic Regulations reg. 152, with a table giving trailers and tankers 45 km/h in built-up areas, 50 km/h on highways and 60 km/h on expressways (D-14b). It gives 1 April 2016 as the approved start date for nationwide enforcement (D-14a). The FRSC portal describes the device as fitted to buses, trucks, vans and tankers (D-15). The FRSC document is from 2021 (*stale*); the gazetted regulation itself was not read.
- **[VERIFIED]** RTSSS: FRSC quotes NRTR 2012 reg. 198(1) requiring inter-state transport operators to set up a Safety Unit headed by a Safety Manager (D-16, *stale*, 2021). The earlier lead that RTSSS applies to fleets of "five or more vehicles" was not found in the FRSC document read and is dropped.
- **[SINGLE-SOURCE]** Safe-To-Load: on 16 April 2026 the Corps Marshal said any vehicle failing Safe-To-Load requirements would not be allowed to load, that tampering with speed limiters would be prosecuted, and that FRSC would deploy "technology-driven compliance systems across depots and transit corridors" (D-17a, D-17b, D-17c). What those systems are is not stated.
- **[SINGLE-SOURCE]** FRSC said in February 2025 that Safe-To-Load ran in 116 active depots and that it had introduced safety valves against spillage (D-18).

**Weights and measures**

- **[VERIFIED]** The Petroleum Measurement Regulations 2023 require measurements and calibrations to be traceable to national or international standards (D-2). The fee schedule in the OCR text lists "Calibration of Truck" at what reads as NGN 5,000 per truck; the figure is OCR-garbled and should be checked against a clean copy.
- **[DATA UNAVAILABLE]** Tolerances for road-tanker compartments and the split of duties with the Weights and Measures Department. The Ministry page returned 404; the Weights and Measures Act PDF was downloaded but not analysed.

### D2. Data, device and security-licensing law

- **[VERIFIED]** Location data is personal data. The NDPA 2023 definition of personal data names "location data" as an identifier (D-21c).
- **[VERIFIED]** Lawful basis: legitimate interest is available under s.25(1)(b)(v) (D-21a), but not where the data subject "would not have a reasonable expectation" of the processing (D-21d, s.25(2)(c)).
- **[VERIFIED]** Notice: before collecting personal data the controller must inform the data subject of identity, lawful basis, purposes, recipients and retention (s.27; D-21e).
- **[VERIFIED]** DPIA: s.28 requires a data privacy impact assessment before high-risk processing (D-21b). GAID 2025 Art. 28(3) makes a DPIA mandatory, and filed with the Commission, for listed cases that include "Systematic monitoring" and deployment of surveillance cameras in publicly accessible places (D-22a, D-22b).
- **[VERIFIED]** GAID Art. 26 requires a Legitimate Interest Assessment before processing on that basis (D-22c). GAID Art. 31 requires a DPIA before deploying software "for the purposes of tracking a data subject" (D-22d).
- **[SINGLE-SOURCE]** A law-firm note (DLA Piper Africa, June 2025) says employers cannot install monitoring systems without justification and explicit employee notification (D-23).
- **[INFERRED]** Continuous driver location tracking, driver-ID and in-cab video are systematic monitoring of identifiable people, so the solution needs a documented lawful basis, an LIA if legitimate interest is used, driver notices, and a DPIA filed with NDPC before go-live. Reasoning: D-21c makes location data personal; D-22b and D-22d trigger the DPIA; D-22c triggers the LIA. Open point for counsel: where drivers are employed by a separate trucking company (see D4), who is controller and who is processor.
- **[DATA UNAVAILABLE]** Any NDPC text specific to vehicle telematics or driver-facing cameras. GAID was searched for "vehicle", "location", "employee", "CCTV", "camera" and "geo"; only the general provisions above were found.
- **[VERIFIED]** NCC type approval is mandatory for communications equipment imported for sale or deployment (D-24). NCC labelling of approved devices is stated as mandatory with enforcement not yet started (same FAQ page).
- **[VERIFIED]** NCC issues a specific licence for "Public Mobile Communications – Vehicular Tracking Services" under s.32 of the Nigerian Communications Act 2003, with a five-year tenure and a condition that the licensee's equipment is type approved before operations (D-25a, D-25b). The NCC fees page lists Automated Vehicle Tracking Services at 5 years and N500,000 in a schedule the page says took effect in January 2007 and is still in effect (D-26).
- **[INFERRED]** A vendor operating a tracking service in Nigeria, as opposed to selling hardware to a licensed operator, probably needs this licence or a licensed local partner. Reasoning: D-25b defines the licensed activity as providing and operating vehicular tracking services. Whether a private in-house system run by the fleet owner needs it was not found.
- **[DATA UNAVAILABLE]** Rules on M2M/IoT SIM registration for trackers; the earlier lead that a State Security Service clearance is required was not found on the fees page and is dropped.
- **[VERIFIED]** Private guards: the Private Guard Companies Act's long title says such companies "must be wholly owned by Nigerians" (D-27a), and s.17 bars approved persons from bearing firearms on duty (D-27b). NSCDC said in May 2025 that an operational licence approved by the Minister of Interior through NSCDC is required (D-28).
- **[INFERRED]** If the client is foreign-owned, guard or escort services cannot be provided directly and armed escorts would need state agencies. Reasoning: D-27a and D-27b. Confirm with counsel; the Act text read is the LFN 2004 copy.

### D3. Infrastructure realities

- **[VERIFIED]** NCC's road-coverage report (December 2025 data, about 292,000 km analysed) found 0.27% of primary roads (326 km) with no service from any operator (D-29a) and called 4G the most balanced technology on roads (D-29b). BusinessDay reported the overall zero-service share as about 0.1% (D-31).
- **[SINGLE-SOURCE]** TechCabal's report of the same NCC briefing gives a less comfortable picture: about 78% of major roads have signal, about 42% have stable 4G/5G, over 120 black spots longer than five kilometres, and over 90% of highway towers running only on diesel generators (D-30a, D-30b, D-30c). The 78%, 42% and 120 figures are not in the NCC slide deck read (D-29) and were not reconciled with the 0.1% figure.
- **[INFERRED]** Devices should buffer data and forward it later, and route coverage should be measured in a pilot. Reasoning: D-30a reports multi-kilometre total signal loss on highways, and D-29a confirms zero-service stretches exist.
- **[SINGLE-SOURCE]** Security curfew: on 6 November 2026 Daily Trust reported that PTD-NUPENG told members to stop depot operations by 6:00 p.m. and barred entry to depots after 5:00 p.m., citing armed robbery and truck hijacking (D-32, D-33). The AllAfrica copy is the same Daily Trust text. The report ties the directive to the Lagos zonal leadership after a meeting at Ibeto; national scope is not stated.
- **[SINGLE-SOURCE]** A tanker with 45,000 litres of petrol was hijacked in Surulere, Lagos, in June 2025 and found empty, with the product offloaded at a filling station (D-34).
- **[SINGLE-SOURCE, promotional]** Signal jammers: a July 2026 Daily Trust piece built around a tracking vendor's CEO says NCC treats unauthorised jammers as illegal and that jammers are changing tracker design (D-35). No prevalence data.
- **[SINGLE-SOURCE]** Import cost: Customs began collecting a 4% FOB levy on imports on 4 August 2025, replacing the 1% CISS fee (D-36). Customs said telecom equipment imports must be certified and classified under its tariff (D-37).
- **[DATA UNAVAILABLE]** Duty rate and HS classification for trackers, sensors and e-seals; customs exchange rate; corridor-level tanker attack data. No new search was run for these in this pass.

### D4. Market shifts and MRS's role

**Dangote direct distribution and the CNG truck count**

| Date | Statement | Tag | Source |
|---|---|---|---|
| 15 Jun 2025 | Dangote refinery says it has "invested in the procurement of" 4,000 CNG tankers; direct distribution to start 15 Aug 2025 | [VERIFIED] (company statement reproduced in full) | D-38a, D-38b |
| 26 Jul 2025 | Dangote Group post: "delighted to receive 4,000 brand-new CNG trucks" | [SINGLE-SOURCE] | D-39 |
| 1 Aug 2025 | Vanguard: "more than 2,000" delivered | [SINGLE-SOURCE] | D-40 |
| 28 Aug 2025 | Legit.ng: about 600 expected in Nigeria by the following week; shipments of 200 and 250 arrived | [SINGLE-SOURCE] | D-41a, D-41b |
| 15 Sep 2025 | Channels TV: "over 1,000" trucks rolled out for the first phase; 4,000 ordered from China | [VERIFIED] (two Channels reports plus Nairametrics on the start date) | D-42, D-43, D-44b |
| 16 Sep 2025 | Aliko Dangote: 10,000 trucks bought, of which 4,000 tankers and 6,000 dry cargo; all 4,000 tankers due by end of October | [SINGLE-SOURCE] | D-44a, D-44c |
| 17–18 Dec 2025 | Dangote says trucks are parked at the refinery and deployment is held up because loading seals have not arrived | [SINGLE-SOURCE] (two sites carrying one article) | D-45, D-46 |
| 3 Mar 2026 | Order of over 1,000 CNG tractors and semi-trailers from BAIC Foton | [SINGLE-SOURCE] | D-47 |

- The July 2025 "received 4,000" post conflicts with the August (600, 2,000) and September (1,000) counts. The later, lower figures come with shipment detail and are more credible. Announced: 4,000 CNG tankers. Delivered by mid-September 2025: about 1,000.
- Channels TV quotes Dangote as "10,250 CNG trucks in operation" by end of November 2025 (D-43), while Nairametrics quotes "a total on the road of 10,250" covering tankers and dry cargo (D-44c). The Nairametrics wording fits the 4,000 + 6,000 breakdown better.
- **[SINGLE-SOURCE, low-tier, date anomaly]** One site (InfoStride) reports a Dangote plan "to roll out 3,550 vehicles" with 450 arrived (D-48, D-48b). Its page metadata shows 30 November 2026 but the content matches August–September 2025 events. Treat as a lead only. It is the one public figure found close to the client's "3,500 trucks", and it refers to a Dangote order, not an MRS fleet.
- **[SINGLE-SOURCE — relevant to the opportunity]** In December 2025 Aliko Dangote was quoted saying the main problem holding back the CNG fleet was that "those seals are not yet here… when you load, you have to seal it, otherwise, the drivers take some of it (fuel) as their own share" (ellipsis is in the source; D-45, D-46). The original outlet behind both copies was not identified.
- **[DATA UNAVAILABLE]** 2026 status: how many CNG tankers are in service, whether seals were fitted, and which states get free delivery. Tried: searches "Dangote CNG trucks 2026 number deployed direct distribution MRS trucks", "Dangote refinery CNG trucks direct distribution status 2026 trucks on the road free delivery states", and "Dangote 'seals are not yet here' CNG trucks drivers".
- **[SINGLE-SOURCE — lead for section E]** Dangote's corporate site carries a teaser that Dangote Transport has launched a "Driver Monitoring Control Room" (D-65). Only the home-page teaser was read; no date or vendor.

**Sayyu Dantata's titles, exactly as each source states them**

| Source | Wording | Id |
|---|---|---|
| Argus (11 Sep 2025) | "Dangote official Alh Sayyu Aliu Dantata" | D-50 |
| ThisDay (10 Sep 2025) | led "the Dangote Refinery delegation"; signed the communiqué for Dangote Refinery | D-52 |
| Arise News (11 Sep 2025) | "founder of MRS Oil" | D-51 |
| SaharaReporters (2 Oct 2025) | "Chairman of MRS Energy Limited"; NUPENG is quoted calling him "the owner of MRS" | D-53a |
| Billionaires.Africa (27 Sep 2025) | half-brother of Aliko Dangote; "his company MRS Holdings"; former director at Dangote Transport | D-54b |
| Leadership (undated profile) | "founder and chief executive of MRS Holdings Ltd" | D-55 |
| Premium Times (11 Sep 2025) | no title given; quotes NUPENG on "his Truck Drivers" | D-49 |

- No source read gives him a title at MRS Oil Nigeria Plc. News Express says MRS Oil Nigeria Plc is 60% owned by MRS Africa Holdings (D-66; undated, low-tier).

**MRS's reported role in the truck programme**

- **[VERIFIED]** NUPENG's 11 September 2025 statement said Dantata told "his Truck Drivers" who were NUPENG-PTD members to remove union stickers on 10 September 2025 (D-49, D-50, D-51 all quote the statement). This is the union's allegation; Dangote's spokesman did not respond to Premium Times.
- **[SINGLE-SOURCE]** SaharaReporters says a company called Direct Trucking Company Limited was set up by Aliko Dangote in partnership with Dantata to deliver fuel to stations, and quotes NUPENG saying it is the recruiting company for "the 10,000 CNG Trucks they are importing" and shares an Apapa address with MRS Energy Limited (D-53a, D-53b). Not confirmed from CAC records in this pass.
- **[SINGLE-SOURCE]** Billionaires.Africa says that when Dangote launched the CNG fleet "MRS acted as the logistics partner, deploying its licences and nationwide network", and quotes an unnamed insider that Dangote holds no licence to truck petroleum products while MRS does (D-54a). It does not say which MRS entity.
- **[INFERRED]** The fleet the client heard about is more likely the Dangote-procured CNG tanker fleet run through a Dangote–Dantata trucking vehicle than a fleet owned by MRS Oil Nigeria Plc. Reasoning: the CNG tankers were bought by Dangote refinery (D-38a); the drivers were reportedly recruited by Direct Trucking Company Limited (D-53b); MRS is described as logistics partner and licence holder, not as buyer (D-54a); the 4,000-ordered and roughly 3,550 figures (D-38a, D-48b) match the client's "4,000 … 3,600 … 3,500" numbers. Owner of the trucks, employer of the drivers and the buyer for a telematics contract are not established from public sources. Hand to sections A and B.

**MRS as Dangote's retail channel**

- **[VERIFIED]** 21 December 2024: Dangote refinery said it had "signed a partnership with MRS" to sell petrol at N935 per litre from MRS retail outlets (D-62). The statement says only "MRS".
- **[VERIFIED]** 21–22 December 2025: Dangote refinery began sales at N739 per litre "across all MRS Oil Nigeria Plc filling stations" (D-63, D-64; both carry the same Dangote statement). The statement claims over 2,000 MRS stations, while Billionaires.Africa gives more than 800 outlets by mid-2025 (D-54). Unreconciled; refer to section A.

**Union and association reactions**

- **[VERIFIED]** NUPENG struck in early September 2025 over the CNG fleet and unionisation and suspended the strike after an MoU brokered with DSS involvement (D-52, D-49). Dangote refinery called the allegations unfounded (D-56).
- **[SINGLE-SOURCE]** NARTO backed NUPENG and rejected free distribution, saying independent transporters operate over 30,000 trucks (D-57).
- **[SINGLE-SOURCE]** DAPPMAN said "free delivery" was misleading because marketers must lift at least 25% of allocations at the gantry; Dangote called the criticism economic sabotage (D-58).
- **[SINGLE-SOURCE]** PETROAN warned of a monopoly (D-59).
- **[VERIFIED]** IPMAN told members to register with the refinery before the 15 September 2025 start (D-60), and in September 2026 asked Dangote to open direct PMS allocation to every registered independent marketer (D-61).

---

## 2. Compliance checklist for a tanker telematics/security vendor

| Requirement | Authority | What it means for the solution | Tag | Source id |
|---|---|---|---|---|
| No tracker or e-seal mandate found | NMDPRA | The sale rests on a business case, not on compliance. Re-check NMDPRA guidelines and the depot checklist before stating this to MRS | [DATA UNAVAILABLE] | D-1, D-2 |
| Bulk road vehicles certified, inspected, records kept, SOPs for loading and offloading | NMDPRA (Safety Regs 2023, reg. 25) | Inspection and maintenance records and SOP evidence are reportable items the platform can hold | [VERIFIED] | D-1a, D-1b |
| Intrinsically safe or explosion-proof electrical and communication apparatus in dangerous areas | NMDPRA (Safety Regs 2023) | Specify hazardous-area certified hardware near tank and gantry; confirm accepted standard with NMDPRA | [VERIFIED] rule; [INFERRED] application | D-1c |
| 45,000-litre maximum load; calibrated truck with valid chart | NMDPRA directive as applied by Dangote refinery | Tank-level and compartment data must match the calibration chart; 2026 status of the cap unknown | [VERIFIED] 2025; [DATA UNAVAILABLE] 2026 | D-11, D-5 |
| Pre-loading Safe Load / Safe-To-Load checklist | NMDPRA, FRSC | Digital pre-trip checklist and evidence of driver fitness and roadworthiness | [VERIFIED] | D-7b, D-17a |
| Anti-spill devices on all trucks | NMDPRA | Hardware must not interfere with manhole covers and valves | [VERIFIED] | D-6b, D-10 |
| Colour-coding and branding of trucks | NMDPRA | Asset identity in the platform should mirror the physical scheme | [SINGLE-SOURCE] | D-6a |
| Speed limiter fitted; tanker limits 45/50/60 km/h | FRSC (NRTR reg. 152) | Do not replace or interfere with the limiter; speed alerts set to these limits; tampering is prosecuted | [VERIFIED] (FRSC document, 2021) | D-14b, D-17b |
| Safety Unit and Safety Manager for inter-state operators | FRSC (RTSSS, NRTR reg. 198) | The safety manager is a likely user of driver-behaviour reports | [VERIFIED] (FRSC document, 2021) | D-16 |
| Daytime driving and depot hours (6am–6pm window; 6pm depot close, 5pm gate close in Lagos zone) | PTD-NUPENG | Geofence and after-hours alerts; expect night parking, which is when theft risk is highest | [SINGLE-SOURCE] | D-6c, D-32 |
| Calibration traceable to national or international standards | NMDPRA (Measurement Regs 2023) | Fuel-level sensors are not custody-transfer instruments unless calibrated and approved; position them as monitoring | [VERIFIED] rule; [INFERRED] application | D-2 |
| Lawful basis and driver notice for location and video data | NDPC (NDPA ss.25, 27) | Written lawful basis, privacy notice to every driver, retention period | [VERIFIED] | D-21a, D-21e |
| Legitimate Interest Assessment | NDPC (GAID Art. 26) | Complete the Schedule 8 template before go-live if relying on legitimate interest | [VERIFIED] | D-22c |
| DPIA, filed with the Commission | NDPC (NDPA s.28; GAID Arts. 28, 31) | Mandatory for systematic monitoring and for tracking software; do it before deployment | [VERIFIED] | D-21b, D-22b, D-22d |
| Cross-border transfer safeguards | NDPC (NDPA s.41) | If data is hosted outside Nigeria, document the transfer basis. Section 41 was read; no excerpt logged | [VERIFIED] (no excerpt) | D-21 |
| Type approval of trackers, modems, cameras with radios | NCC | Obtain NCC type approval for each device model before import | [VERIFIED] | D-24, D-25a |
| Vehicular Tracking Services licence (5 years, N500,000 in the 2007 schedule) | NCC | Hold the licence or work through a licensed Nigerian operator | [VERIFIED] licence exists; [INFERRED] that the vendor needs it | D-25b, D-26 |
| Private guard company licence; wholly Nigerian-owned; no firearms | Minister of Interior via NSCDC | Guards or escorts only through a licensed Nigerian company; armed escort only via state agencies | [VERIFIED] | D-27a, D-27b, D-28 |
| 4% FOB import levy; certification of telecom imports | Nigeria Customs Service | Add to landed hardware cost; duty rate and HS code still to be found | [SINGLE-SOURCE] | D-36, D-37 |
| Signal gaps on highways | (operating condition) | Store-and-forward, multi-network SIM, pilot survey per route | [VERIFIED] gaps exist; [INFERRED] design response | D-29a, D-30a |

---

## 3. Sources (all opened in this run; access date 2026-12-02)

"How fetched": curl = curl with browser user-agent; PDF = curl then pdftotext; PW = Playwright Chromium. Excerpts match after whitespace normalisation.

| id | URL | publisher | publication date | access date | verbatim excerpt | how fetched |
|---|---|---|---|---|---|---|
| D-1a | https://faolex.fao.org/docs/pdf/nig218790.pdf | NMDPRA regulation, Official Gazette No. 106 (FAOLEX copy) | 2023-06-13 | 2026-12-02 | "the vessels, wagons and vehicles are adequately inspected and maintained in accordance with the requirements of the Authority and other relevant local and international codes and standards" | PDF |
| D-1b | same as D-1a | same | 2023-06-13 | 2026-12-02 | "standard operating procedures are developed and maintained for storage, loading, transportation and offloading operations for all classes of petroleum and its derivatives" | PDF |
| D-1c | same as D-1a | same | 2023-06-13 | 2026-12-02 | "apparatus used for communication purpose within a dangerous area, shall be certified intrinsically safe in conformity with acceptable and recognised standards" | PDF |
| D-2 | https://faolex.fao.org/docs/pdf/nig219192.pdf | NMDPRA regulation, S.I. 4 of 2023 (FAOLEX scan) | 2023 | 2026-12-02 | "A licensee or permit holder shall ensure that measurements and calibrations made under these Regulations have traceability to national or international measurement standards." | PDF (scanned; embedded OCR text) |
| D-3 | https://nairametrics.com/2025/02/20/nmdpra-bans-60000-litre-fuel-tankers-from-depots-to-curb-accidents/ | Nairametrics | 2025-02-20 | 2026-12-02 | "The first stakeholder’s technical committee met today to drill down and put timelines for about 10 resolutions that had been taken" | curl |
| D-4 | https://nannews.ng/fg-bans-60000-litres-petrol-tankers-from-march-1/ | News Agency of Nigeria | 2025-02-20 | 2026-12-02 | "agreed that from March 1, any truck with an axle load of more than 60,000 litres of hydrocarbon would not be allowed to load at any depot" | curl |
| D-5 | https://businessday.ng/news/article/fg-bans-fuel-tankers-over-60000-litres-from-march-1-2025/ | BusinessDay | 2025-02-19 | 2026-12-02 | "by the fourth quarter of 2025, no truck with a capacity exceeding 45,000 litres will be permitted to load petroleum products" | curl |
| D-6a | https://businessday.ng/energy/article/nmdpra-limits-fuel-trucks-to-45000-liters-by-q4-2025/ | BusinessDay | 2025-05-21 | 2026-12-02 | "Operators are now required to colour-code and brand their trucks to improve traceability and regulatory oversight." | curl |
| D-6b | same as D-6a | BusinessDay | 2025-05-21 | 2026-12-02 | "all trucks must be equipped with anti-spill kits to minimise product loss and fire risk during accidents" | curl |
| D-6c | same as D-6a | BusinessDay | 2025-05-21 | 2026-12-02 | "Petroleum product distribution must now comply with the 6am to 6pm driving window" | curl |
| D-7 | https://guardian.ng/news/nmdpra-to-cut-petroleum-truck-loading-capacity-to-45000-litres/ | The Guardian (NG) | 2025-05-22 | 2026-12-02 | "where it adopted a 10-point resolution to improve operational safety from loading depots to discharge points" | PW |
| D-7b | same as D-7 | The Guardian (NG) | 2025-05-22 | 2026-12-02 | "We now operate with a 10-page checklist that every truck must comply with before loading." | PW |
| D-8 | https://dailytrust.com/nmdpra-to-limit-petrol-trucks-to-45000-litres-by-september/ | Daily Trust | 2025-05-22 | 2026-12-02 | "We start with 60,000 now and by Q4 this year, 2025, we get to that target of 45,000" | curl |
| D-9 | https://www.legit.ng/business-economy/economy/1644470-operators-continue-loading-fgs-ban-60000-litre-fuel-tankers-details-emerge | Legit.ng (citing Punch) | 2025-03-10 | 2026-12-02 | "The operators claim that the implementation of the ban was pushed forward by six months to October 1, 2025, although there appears to be no official documentation to that effect." | curl |
| D-10 | https://www.thecable.ng/anti-spill-devices-litre-limit-nmdpra-mulls-stricter-tanker-regulations-to-prevent-explosions | TheCable | 2025-07-29 | 2026-12-02 | "Ensuring that only trucks fitted with anti-spill devices and proper safety fittings are permitted to load products, amongst other intervention approaches." | PW |
| D-11 | https://www.legit.ng/business-economy/energy/1679971-end-overloading-dangote-refinery-begins-strict-45000-litre-limit-fuel-trucks/ | Legit.ng | 2025-10-23 | 2026-12-02 | "Kindly ensure all trucks are calibrated accordingly and have a valid chart reflecting the same. This directive takes effect from November 1, 2025." | curl |
| D-12 | https://thesun.ng/apprehension-as-dangote-refinery-enforces-45000-litre-cap-on-fuel-trucks/ | The Sun (NG) | 2025-10-27 | 2026-12-02 | "We know this is not a new directive by NMDPRA, but the willingness of the truck owners to comply has been slow." | curl |
| D-13 | https://www.legit.ng/business-economy/energy/1667437-new-rule-fuel-tankers-nigeria-banned-loading-45000-litres-october | Legit.ng | 2025-08-03 | 2026-12-02 | "authorities now require tankers to be fitted with spill-proof safety covers, which are meant to prevent fuel leakage when accidents occur" | curl |
| D-13b | same as D-13 | Legit.ng | 2025-08-03 | 2026-12-02 | "From October 1, 2025, fuel tankers in Nigeria will no longer be allowed to load more than 45,000 litres of petrol at a time." | curl |
| D-14a | https://frsc.gov.ng/wp-content/uploads/2021/08/Speed-Limiting-Device-Implementation-in-Nigeria_The-Journey-So-Far.pdf | FRSC | 2021 (stale) | 2026-12-02 | "Presidential endorsement of 1st April, 2016 was approved as start date for nationwide enforcement" | PDF |
| D-14b | same as D-14a | FRSC | 2021 (stale) | 2026-12-02 | "Regulation 152 (1) specifies the maximum speed limits for all categories of vehicles as shown in the table below" | PDF |
| D-15 | https://speedlimiter.frsc.gov.ng/ | FRSC Speed Limiting Device Portal | undated | 2026-12-02 | "A Speed Limiting Device is an electronic device fitted in a vehicle (Buses, Trucks, Vans Tankers etc) with a view of ensuring the vehicle maintains a speed limit" | PW |
| D-16 | https://frsc.gov.ng/wp-content/uploads/2021/08/The-Road-Transport-Safety-Standardization-Scheme-RTSSS.pdf | FRSC | 2021 (stale) | 2026-12-02 | "road transport services shall establish a Safety Unit, appoint a Safety Manager as head of the Unit who shall ensure that operational standards are maintained" | PDF |
| D-17a | https://nannews.ng/frsc-tightens-enforcement-on-unsafe-tankers-nationwide/ | News Agency of Nigeria | 2026-04-16 | 2026-12-02 | "any vehicle that failed to meet Safe-to-Load requirements would not be permitted to load petroleum products under any circumstance" | curl |
| D-17b | same as D-17a | News Agency of Nigeria | 2026-04-16 | 2026-12-02 | "tampering with speed limiting devices and other critical safety systems would attract strict enforcement actions, including prosecution" | curl |
| D-17c | same as D-17a | News Agency of Nigeria | 2026-04-16 | 2026-12-02 | "intensify monitoring through physical inspections and deployment of technology-driven compliance systems across depots and transit corridors" | curl |
| D-18 | https://gazettengr.com/frsc-says-steps-taken-to-reduce-petrol-tanker-crashes-in-nigeria/ | Peoples Gazette | 2025-02-19 | 2026-12-02 | "This measure has been implemented in 116 active depots across the country, and has significantly reduced the number of petrol tanker crashes on Nigerian highways" | curl |
| D-19 | https://www.brr.gov.gh/acc/registry/docs/NATIONAL%20PETROLEUM%20AUTHORITY%20(BULK%20ROAD%20VEHICLE%20TRACKING%20AND%20VOLUME%20MONITORING)%20REGULATIONS,%202016%20(L.I.%202251).pdf | Ghana regulation L.I. 2251 (Business Regulatory Reforms registry) | 2016 (comparator) | 2026-12-02 | "the installation of tracking devices approved by the Authority, on each bulk road vehicle" | PDF |
| D-20 | https://www.thisdaylive.com/2022/10/31/falana-hands-nmdpra-seven-days-ultimatum-to-explain-n17bn-petrol-tracking-facility/ | ThisDay | 2022-10-31 (stale) | 2026-12-02 | "demanding an explanation on the N17 billion tracking device installed by the Petroleum Equalisation Fund (PEF) in 2018" | curl |
| D-21a | https://ncc.gov.ng/media/801/view | Nigeria Data Protection Act 2023, Official Gazette No. 119 (NCC-hosted copy) | 2023-07-01 | 2026-12-02 | "for the purposes of the legitimate interests pursued by the data controller or data processor, or by a third party to whom the data is disclosed" | PDF |
| D-21b | same as D-21a | same | 2023-07-01 | 2026-12-02 | "a data controller shall, prior to the processing, carry out a data privacy impact assessment" | PDF |
| D-21c | same as D-21a | same | 2023-07-01 | 2026-12-02 | "identifier such as a name, an identification number, location data, an online identifier" | PDF |
| D-21d | same as D-21a | same | 2023-07-01 | 2026-12-02 | "the data subject would not have a reasonable expectation that the personal data would be processed in the manner envisaged" | PDF |
| D-21e | same as D-21a | same | 2023-07-01 | 2026-12-02 | "the data controller shall inform the data subject of the" | PDF |
| D-22a | https://ndpc.gov.ng/wp-content/uploads/2025/07/NDP-ACT-GAID-2025-MARCH-20TH.pdf | Nigeria Data Protection Commission, GAID 2025 | 2025-03-20 (per file name) | 2026-12-02 | "Deployment of surveillance cameras in places that may be accessed by members of the public" | PDF |
| D-22b | same as D-22a | NDPC | 2025-03-20 | 2026-12-02 | "A DPIA is mandatory and shall be filed with the Commission in any of the following circumstances" | PDF |
| D-22c | same as D-22a | NDPC | 2025-03-20 | 2026-12-02 | "Carry out Legitimate Interest Assessment (as prescribed in Schedule 8) before embarking on data processing" | PDF |
| D-22d | same as D-22a | NDPC | 2025-03-20 | 2026-12-02 | "deploys or intends to deploy data processing software for the purposes of tracking a data subject or enabling a communication link with a data subject" | PDF |
| D-23 | https://www.dlapiperafrica.com/en/nigeria/insights/2025/workplace_surveillance_and_employee_rights | DLA Piper Africa (Olajide Oyewole LLP) — law-firm commentary | 2025-06-26 (date shown on page) | 2026-12-02 | "organisations cannot simply install monitoring systems without justification and explicit employee notification" | curl |
| D-24 | https://consumer.ncc.gov.ng/information-education/faqs/9-type-approvals | Nigerian Communications Commission | undated | 2026-12-02 | "NCC Type approval is mandatory for all communications equipment to be imported for sale or deployment in Nigeria." | curl |
| D-25a | https://ncc.gov.ng/media/829/view | NCC — licence template, Vehicular Tracking Services | undated | 2026-12-02 | "The Licensee shall ensure that its equipment is type approved by the Commission or a body approved by or accredited to the Commission before commencing operations" | PDF |
| D-25b | same as D-25a | NCC | undated | 2026-12-02 | "to provide and operate Public Mobile Communications - Vehicular Tracking Services (hereinafter referred to as the “Licensed Undertaking”) within Nigeria" | PDF |
| D-26 | https://ncc.gov.ng/licensing-regulation/licensing/fees-pricing | NCC | schedule effective January 2007 (stale; page footer 2025) | 2026-12-02 | "This took effect in January 2007 and is currently in effect." | curl |
| D-27a | https://placng.org/lawsofnigeria/laws/P30.pdf | Private Guard Companies Act, Cap P30 LFN 2004 (PLAC copy) | 1986 Act; LFN 2004 | 2026-12-02 | "licensing of private guard companies which must be wholly owned by Nigerians and other matters ancillary thereto" | PDF |
| D-27b | same as D-27a | same | LFN 2004 | 2026-12-02 | "No person approved under the provisions of this Act shall bear or possess any firearm or ammunition in the course of his duties." | PDF |
| D-28 | https://www.thisdaylive.com/2025/05/29/nscdc-seals-chinese-security-firm-six-others-for-operating-illegally-in-abuja/ | ThisDay | 2025-05-29 | 2026-12-02 | "you must not only register with the Corporate Affairs Commission but also obtain an operational licence approved by the Minister of Interior through the NSCDC" | curl |
| D-29a | https://ncc.gov.ng/sites/default/files/2026-01/Connectivity-on-the-Move---Major-Roads-Network.pdf | NCC (Ookla analytics) | December 2025 data; posted 2026-01 | 2026-12-02 | "Primary Roads: 0.27% (326 km) have no service from any operator." | PDF |
| D-29b | same as D-29a | NCC | 2026-01 | 2026-12-02 | "Signal Quality: 4G (LTE) is the most balanced performer, with >97% quality compliance." | PDF |
| D-30a | https://techcabal.com/2026/01/29/mobile-coverage-reaches-78-of-nigerias-major-roads-ncc-says/ | TechCabal | 2026-01-29 | 2026-12-02 | "Over 120 “critical black spots” were flagged, defined as highway sections longer than five kilometres with total signal loss" | PW |
| D-30b | same as D-30a | TechCabal | 2026-01-29 | 2026-12-02 | "Over 90% of highway towers rely solely on diesel generators, making service maintenance costlier than in cities" | PW |
| D-30c | same as D-30a | TechCabal | 2026-01-29 | 2026-12-02 | "only around 42% of these corridors offer stable, high-speed 4G or 5G connectivity" | PW |
| D-31 | https://businessday.ng/technology/article/terrain-challenges-slow-road-network-quality-despite-0-1-zero-gap-coverage/ | BusinessDay | 2026-01-28 | 2026-12-02 | "with only about 0.1 percent of surveyed routes showing complete zero-service gaps" | curl |
| D-32 | https://dailytrust.com/?p=1973320 | Daily Trust | 2026-11-06 | 2026-12-02 | "has directed its members to stop depot operations by 6:00 p.m. daily as part of measures to address rising insecurity along highways" | curl |
| D-33 | https://allafrica.com/stories/202611060637.html | AllAfrica (syndicated Daily Trust; same text as D-32) | 2026-11-06 | 2026-12-02 | "The union also barred petroleum tanker drivers from entering depots after 5:00 p.m., citing increasing cases of armed robbery and truck hijacking targeting drivers and their vehicles." | curl |
| D-34 | https://www.premiumtimesng.com/news/top-news/803930-police-arrest-seven-suspects-linked-to-tanker-hijack-in-lagos.html | Premium Times | 2025-06-28 | 2026-12-02 | "his vehicle, loaded with 45,000 litres of petrol, had been hijacked while in transit through the Alaka area of Surulere, Lagos" | curl |
| D-35 | https://dailytrust.com/?p=1927793 | Daily Trust (vendor-led piece; promotional) | 2026-07-12 | 2026-12-02 | "The NCC has repeatedly warned that signal jammers are illegal under the Nigerian Communications Act" | curl |
| D-36 | https://allafrica.com/stories/202508070485.html | AllAfrica (syndicated Daily Trust); first paragraphs only, rest paywalled | 2025-08-06 | 2026-12-02 | "has officially started collecting the 4% Free On Board (FOB) levy on imports as of Monday, August 4, 2025" | PW |
| D-37 | https://nairametrics.com/2025/10/03/nigeria-customs-ncc-partner-to-tighten-monitoring-of-imported-communication-devices | Nairametrics | 2025-10-03 | 2026-12-02 | "must be subjected to proper certification and classification under the Customs’ tariff regime" | curl |
| D-38a | https://gazettengr.com/dangote-deploys-4000-cng-tankers-to-enhance-distribution-network-nationwide-for-pms-diesel/ | Peoples Gazette (Dangote refinery statement in full) | 2025-06-15 | 2026-12-02 | "Dangote Refinery has invested in the procurement of 4,000 brand-new Compressed Natural Gas (CNG)-powered tankers" | curl |
| D-38b | same as D-38a | Peoples Gazette | 2025-06-15 | 2026-12-02 | "Effective 15th of August 2025, the Refinery will begin the distribution of Premium Motor Spirit (PMS) and diesel" | curl |
| D-39 | https://nairametrics.com/?p=519946 | Nairametrics | 2025-07-26 | 2026-12-02 | "We are delighted to receive 4,000 brand-new CNG trucks as part of our bold distribution initiative" | curl |
| D-40 | https://allafrica.com/stories/202508010199.html | AllAfrica (syndicated Vanguard); first paragraphs only, rest paywalled | 2025-08-01 | 2026-12-02 | "has taken delivery of more than 2,000 Compressed Natural gas, CNG trucks and ready for nationwide distribution of petroleum products to end-users" | PW |
| D-41a | https://www.legit.ng/business-economy/energy/1671509-dangote-update-delay-fuel-distribution-plan-cng-trucks | Legit.ng | 2025-08-28 | 2026-12-02 | "only about 600 of the 4,000 trucks ordered from China are expected to be in Nigeria by next week" | curl |
| D-41b | same as D-41a | Legit.ng | 2025-08-28 | 2026-12-02 | "About 200 units arrived in the first shipment, 250 in the second, while another 150 are due to arrive in Lagos next week." | curl |
| D-42 | https://www.channelstv.com/2025/09/15/photos-dangotes-cng-trucks-begin-product-loading/ | Channels Television | 2025-09-15 | 2026-12-02 | "has rolled out over 1,000 Compressed Natural Gas-powered trucks to begin the first phase of its direct fuel distribution scheme" | PW |
| D-43 | https://www.channelstv.com/?p=959054 (resolves to /2025/09/15/dangote-dismisses-monopoly-claims-rolls-out-4000-cng-trucks/) | Channels Television | 2025-09-15 | 2026-12-02 | "By the end of November, we will have 10,250 CNG trucks in operation" | PW |
| D-44a | https://nairametrics.com/?p=523207 | Nairametrics | 2025-09-16 | 2026-12-02 | "We bought 10,000: 4,000 tankers, 6,000 dry cargo." | curl |
| D-44b | same as D-44a | Nairametrics | 2025-09-16 | 2026-12-02 | "officially began direct petrol (PMS) supply to 11 states on September 15, 2025" | curl |
| D-44c | same as D-44a | Nairametrics | 2025-09-16 | 2026-12-02 | "By the end of October, all 4,000 tankers will be there. But by the end of November, we’ll have a total on the road of 10,250." | curl |
| D-45 | https://thepodiummedia.com/?p=177644 | The Podium Media (republished article; low-tier) | 2025-12-18 | 2026-12-02 | "The Nigerian billionaire disclosed that the sealing mechanism needed for fuel loading is one of the main unsolved problems." | curl |
| D-46 | https://www.ghanaweb.com/GhanaHomePage/africa/Dangote-hits-pause-on-CNG-rollout-2014132 | GhanaWeb (same article as D-45) | 2025-12-17 | 2026-12-02 | "The Nigerian billionaire disclosed that the sealing mechanism needed for fuel loading is one of the main unsolved problems." | PW |
| D-47 | https://nairametrics.com/?p=533551 | Nairametrics (quoting BAIC Foton statement) | 2026-03-03 | 2026-12-02 | "The signed logistics transport project involves an order of over 1,000 vehicles, including CNG tractors and semi-trailers." | curl |
| D-48 | https://www.theinfostride.com/shipping-delays-stall-dangotes-cng-truck-deployment-450-units-delivered/ | InfoStride (low-tier; lead only) | page metadata 2026-11-30; content matches Aug–Sep 2025 | 2026-12-02 | "Out of the total order, only 450 trucks have so far arrived in the country, with the remainder still stranded in transit" | curl |
| D-48b | same as D-48 | InfoStride | as D-48 | 2026-12-02 | "slowing down its ambitious plan to roll out 3,550 vehicles" | curl |
| D-49 | https://www.premiumtimesng.com/news/top-news/820472-dangote-refinery-nupeng-accuses-dantata-of-disregarding-fgs-resolution-threatens-industrial-action.html | Premium Times | 2025-09-11 | 2026-12-02 | "instructed all his Truck Drivers who are NUPENG-PTD members for several years to remove the union stickers from their trucks" | curl |
| D-50 | https://www.argusmedia.com/en/news-and-insights/latest-market-news/2730785-nigerian-union-poised-to-resume-strike-correction | Argus Media | 2025-09-11 | 2026-12-02 | "Dangote official Alh Sayyu Aliu Dantata had ordered Nupeng truck drivers to remove "union stickers" from their trucks on 10 September" | curl |
| D-51 | https://www.arise.tv/nupeng-places-members-on-red-alert-threatens-to-resume-nationwide-strike-over-dispute-with-mrs | Arise News | 2025-09-11 | 2026-12-02 | "the union accused Alhaji Sayyu Dantata, founder of MRS Oil, of instigating fresh hostilities against its members" | curl |
| D-52 | https://www.thisdaylive.com/2025/09/10/dss-brokers-truce-as-oil-workers-call-off-nationwide-strike/ | ThisDay | 2025-09-10 | 2026-12-02 | "and the Dangote Refinery delegation, led by Sayyu Dantata, were also present" | curl |
| D-53a | https://saharareporters.com/2025/10/02/breaking-dangote-backed-new-trucking-company-writes-nupeng-says-drivers-reject-union | SaharaReporters | 2025-10-02 | 2026-12-02 | "is a new logistics venture established by Alhaji Aliko Dangote, in partnership with Alhaji Sayyu Aliu Dantata, Chairman of MRS Energy Limited" | curl |
| D-53b | same as D-53a | SaharaReporters (quoting NUPENG) | 2025-10-02 | 2026-12-02 | "The Direct Trucking Company Limited is the recruiting company that was formed by him and Alh Aliko Dangote for the 10,000 CNG Trucks they are importing" | curl |
| D-54a | https://www.billionaires.africa/2025/09/27/nigerian-billionaire-sayyu-dantata-emerges-as-biggest-winner-from-dangote-refinerys-fuel-boom | Billionaires.Africa | 2025-09-27 | 2026-12-02 | "MRS acted as the logistics partner, deploying its licences and nationwide network to move products" | curl |
| D-54b | same as D-54a | Billionaires.Africa | 2025-09-27 | 2026-12-02 | "A former director at Dangote Transport, he set up MRS in 1995 as a modest haulage business moving petroleum products to end-users." | curl |
| D-55 | https://leadership.ng/sayyu-dantata-the-quiet-architect-powering-west-africas-energy-revolution/ | Leadership (profile piece) | not shown on page | 2026-12-02 | "As the founder and chief executive of MRS Holdings Ltd, he has built a formidable enterprise spanning West Africa" | PW |
| D-56 | https://gazettengr.com/?p=407234 | Peoples Gazette (Dangote refinery response) | 2025-09-12 | 2026-12-02 | "Central to NUPENG’s allegations is the roll-out of over 4,000 CNG-powered bulk trucks, which the union claims could displace existing jobs." | curl |
| D-57 | https://allafrica.com/stories/202509090244.html | AllAfrica (syndicated Premium Times); first paragraphs only | 2025-09-08 | 2026-12-02 | "potential to eliminate independent transporters who operate over 30,000 trucks across the country" | PW |
| D-58 | https://www.thecable.ng/certain-persons-undermining-our-fuel-distribution-scheme-says-dangote-refinery | TheCable | September 2025 (page timestamp 15 Sep 2025) | 2026-12-02 | "marketers are required to lift at least 25 percent of their allocations directly from the refinery gantry" | PW |
| D-59 | https://www.legit.ng/business-economy/energy/1659865-petroan-fears-job-loss-business-shutdown-dangote-refinery-plans-nationwide-fuel-distribution | Legit.ng | 2025-06-16 | 2026-12-02 | "poses a threat of creating a monopoly in the downstream oil sector" | curl |
| D-60 | https://www.arise.tv/dangote-refinery-fuel-marketers-trade-blame-over-pricing-supply-as-ipman-orders-members-to-register/ | Arise News | 2025-09-14 | 2026-12-02 | "has directed its members who are yet to register with the Dangote Refinery to immediately do so ahead of the commencement of direct fuel supply on Monday" | curl |
| D-61 | https://www.legit.ng/business-economy/energy/1730251-ipman-urges-dangote-refinery-extend-direct-pms-allocation-independent-marketers/ | Legit.ng | 2026-09-11 | 2026-12-02 | "to open its direct Premium Motor Spirit (PMS) allocation to every registered independent marketer in the country" | curl |
| D-62 | https://nairametrics.com/2024/12/21/mrs-slashes-pump-price-to-n935-per-litre-after-partnership-with-dangote-refinery | Nairametrics (quoting Dangote statement) | 2024-12-21 | 2026-12-02 | "we have signed a partnership with MRS to sell petrol from its retail outlets nationwide at N935 per litre" | curl |
| D-63 | https://businessday.ng/news/article/dangote-refinery-launches-nationwide-pms-sales-at-n739-per-litre-via-mrs-stations/ | BusinessDay (Dangote statement) | 2025-12-21 | 2026-12-02 | "at a pump price of ₦739 per litre across all MRS Oil Nigeria Plc filling stations" | curl |
| D-64 | https://guardian.ng/news/dangote-launches-nationwide-pms-sales-at-n739-via-mrs-stations/ | The Guardian (NG) (same Dangote statement) | 2025-12-22 | 2026-12-02 | "at a pump price of N739 per litre across all MRS Oil Nigeria Plc filling stations" | PW |
| D-65 | https://dangote.com/?p=2776 (redirects to home page; home-page teaser read) | Dangote Industries Limited | undated | 2026-12-02 | "Dangote Transport has taken another major step towards improving road safety with the launch of a state-of-the-art Driver Monitoring Control Room" | curl |
| D-66 | https://newsexpressngr.com/news/277838/meet-sayyu-dantata-dangotes-half-brother-and-backbone | News Express (low-tier) | not shown | 2026-12-02 | "In 2024, MRS Oil Nigeria Plc, 60% owned by MRS Africa Holdings, posted strong financial results" | curl |

---

## 4. Unopened leads [UNVERIFIED-SNIPPET]

Not opened or not readable in this run. Nothing here is relied on above.

| Lead | URL | Why unopened |
|---|---|---|
| Bloomberg, 27 Aug 2025: refinery had received about 15% of 4,000 trucks (search summary) | https://www.bloomberg.com/news/articles/2025-08-27/dangote-fuel-rollout-delayed-by-china-truck-shipping-bottleneck | 403 |
| S&P Global, Dangote distribution launch and union strike reports | https://www.spglobal.com/energy/en/news-research/latest-news/refined-products/061625-nigerias-dangote-oil-refinery-launches-fuel-distribution-service-to-curb-prices ; .../crude-oil/090825-nigerian-unions-threaten-dangote-with-nationwide-logistics-strikes | 403 "Access Denied" (curl and Playwright) |
| S&P Global "Nigeria Fuel Retail" PDF (market shares) | https://www.spglobal.com/content/dam/spglobal/ci/en/documents/general/west-africa/Nigeria-Fuel-Retail.pdf | 403 |
| Vanguard, Mar 2026: "Dangote's partner station MRS, NNPC raise petrol price" | https://www.vanguardngr.com/2026/03/dangotes-partner-station-mrs-nnpc-raise-petrol-price-by-n100-litre/ | Cloudflare challenge |
| Channels TV, 21 Dec 2024: Dangote–MRS N935 partnership | https://www.channelstv.com/2024/12/21/dangote-refinery-partners-mrs-to-sell-petrol-at- (URL truncated in search result) | Cloudflare challenge; D-62 covers the fact |
| Leadership: CNG trucks seen discharging at Conoil and MRS stations in Ikeja (search summary) | https://leadership.ng/?p=471044 ; https://leadership.ng/?p=450540 | Cloudflare block |
| TheCable: why free delivery has not moved pump prices | https://www.thecable.ng/dangote-refinery-why-free-delivery-of-pms-is-yet-to-impact-petrol-price | Cloudflare block |
| TheCable: Dangote response to DAPPMAN; first NNPC trucks at Dangote (Sep 2024) | https://www.thecable.ng/response-to-dappmans-misleading-press-statement ; https://www.thecable.ng/first-set-of-nnpc-trucks-lift-petrol-at-dangote-refinery | not retried (lower value) |
| FRSC page on stakeholder measures against tanker crashes | https://frsc.gov.ng/?p=4144 | redirects to FRSC home page |
| FRSC RTSSS portal | https://rtsss.frsc.gov.ng/about | connection failed |
| NSCDC private guard licensing page | https://nscdc.gov.ng/?p=2566 | 404 |
| Ministry Weights and Measures page | https://fmiti.gov.ng/weights-measures/ | 404 |
| KPMG NDPA review | https://assets.kpmg.com/content/dam/kpmg/ng/pdf/nigeria-data-protection-act2023_kpmg-review.pdf | 404; statute read instead (D-21) |
| Mexico and Kenya fuel-truck GPS rules (comparators from search) | https://www.argusmedia.com/en/news-and-insights/latest-market-news/2735286-mexico-rolls-out-qr-gps-rules-for-fuel-trucks ; https://www.businessdailyafrica.com/bd/corporate/shipping-logistics/fuel-truckers-to-install-gps-trackers-in-proposed-regulations-5520080 | not opened (outside Nigeria scope) |
| Subsidy removal 2023, NNPC first lifting 2024, Ardova–Enyo, NNPC–OVH, highway kidnapping reports, Kaduna jammer arrest, Mondaq guides, Eleos type-approval article | D-53 to D-57, D-86, D-87, D-47, D-48, D-50, D-27, D-37, D-32 of the previous version | dropped as low value for this section or stale; several were downloaded but not analysed |
| Downloaded but not analysed: Weights and Measures Act (placng.org/lawsofnigeria/laws/W3.pdf); NCC type-approval standards page; NCC Rural Connectivity keynote | — | time; no claim rests on them |

---

## 5. Access problems

1. **WebFetch did not work** for any Nigerian host tried (www.channelstv.com, www.thecable.ng, allafrica.com returned "host not allowed / ENOTFOUND"). curl through the session proxy worked for most hosts, so all fetching was done with curl or Playwright.
2. **Cloudflare or bot blocks (403) on curl:** guardian.ng, www.thecable.ng, www.channelstv.com, techcabal.com, leadership.ng, www.vanguardngr.com, www.spglobal.com, www.bloomberg.com, www.intellinews.com, theenergyyear.com, and some allafrica.com archive pages. Playwright got through for guardian.ng, thecable.ng (some pages), channelstv.com (some pages), techcabal.com, ghanaweb.com and one leadership.ng page. It did not get through for spglobal.com, vanguardngr.com, bloomberg.com and most leadership.ng URLs.
3. **AllAfrica archive paywall:** D-36, D-40 and D-57 show only the first two paragraphs. Excerpts come from those paragraphs.
4. **NMDPRA primary material:** www.nmdpra.gov.ng loads as a script-driven app; no press release, circular or guideline on truck limits, the ten resolutions or the 10-page checklist could be located. The two regulations were read from FAOLEX copies of the gazette, not from NMDPRA's site.
5. **Scanned PDF:** the Petroleum Measurement Regulations copy (D-2) is a scan with embedded OCR text. Wording may differ slightly from the gazette (for example "NGN5.000 per tuck"), and a string match depends on using the same embedded text.
6. **PDF excerpts** span line breaks, and in the gazettes margin notes sit beside the text. Matching was done with all whitespace collapsed; `pdftotext` without `-layout` gives the cleanest match for D-1 and D-21.
7. **Date anomalies:** InfoStride (D-48) carries a 30 November 2026 timestamp on content that matches 2025 events. Leadership (D-55), News Express (D-66) and the Dangote home page (D-65) show no article date.
8. **Dropped from the earlier version because not confirmed on the page read:** RTSSS "five or more vehicles" threshold; State Security Service clearance for the NCC tracking licence; the N10 million share capital and N500,000 fee for private guard companies; NCC population-coverage figures (86%, 23 million).
9. The scratch folder is shared with other workers and a helper script was overwritten mid-run; it was recreated under a separate folder. No fetched data was affected.
