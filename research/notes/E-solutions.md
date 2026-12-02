# E. Solution landscape — research notes

Run date (access date for every source): 2026-12-02. Worker: section E.

## 0. READ FIRST — evidence status of this file

**No page could be opened in this run.** The session's network policy blocks every outbound host except four unrelated ones, so `WebFetch` failed on every URL tried (8/8, `getaddrinfo ENOTFOUND`) and `curl` was refused by the proxy (403). Only `WebSearch` worked. Consequences:

- **Every source below is SNIPPET-ONLY.** Nothing in this file meets the brief's [VERIFIED] bar. No finding is tagged [VERIFIED].
- "Excerpt" cells contain the quoted fragments exactly as the search tool returned them. They were **not** string-matched against the live page and may be truncated or lightly altered by the search tool. A reviewer must re-fetch before any of this goes into the client report.
- Where the search tool gave a fragment without tying it unambiguously to one URL, the source row says **URL ATTRIBUTION UNCERTAIN**.
- Tags used: [SINGLE-SOURCE] = one non-vendor source, snippet only; [PROMOTIONAL] = vendor/reseller/marketplace material, snippet only; [INFERRED]; [DATA UNAVAILABLE]. Read every [SINGLE-SOURCE]/[PROMOTIONAL] as "lead to verify", not as established fact.
- Vendors are listed only if they appeared in this run's search results. Well-known tanker-electronics names that did **not** surface with usable content (e.g. Scully, Alfons Haar, Sening/TechnipFMC, MechTronic, Emco Wheaton, Streamax, Samsara as a tanker vendor, Escort, Halogen, Tracker.ng) are deliberately **not** described — see Access problems.

---

## 1. Findings

### E1. Technology options (how it works, limits)

**GPS/GNSS telematics + geofencing**
- [SINGLE-SOURCE] India's public-sector oil marketers specify GPS vehicle tracking with geofenced supply points and outlets: BPCL's tender annexure says supply points and retail-outlet geofences "shall be mapped in VTS system" (E-30). BPCL sized its programme at about 13,250 existing tank lorries plus ~2,500 to be inducted (E-30).
- [SINGLE-SOURCE] Mexico (Sept 2025 rules) requires fuel trucks to carry GPS, with permit holders given 30 business days to install; the search summary adds 30-second reporting and one-year history retention (not returned as a quote) (E-35). A March 2026 report says device distribution stalled (E-35b).
- [PROMOTIONAL] On-device geofence logic (no server needed) is offered so control rules still apply without coverage (E-9).
- Limits [INFERRED]: GPS alone shows where a truck stopped, not whether product left a compartment; every outcome source below pairs it with seals, level sensing or cameras. Reasoning: E-29 (India) reports no pilferage on GPS trucks yet E-28 and the 2015 Indian answers summarised in search show theft continuing where only location/locks were used.

**CAN-bus fuel data (running tank)**
- [PROMOTIONAL] Teltonika argues CAN data "ensures higher fuel monitoring accuracy" because it needs no per-tank calibration (E-12).
- [PROMOTIONAL] Counter-view from Technoton: J1939 messages may be "corrupted, missing or encrypted", accuracy "is usually lower", and readings are temperature-dependent with false alarms (E-13).
- [PROMOTIONAL] Mapon documentation: factory sensors carry "up to 15% measurement error" and exist to warn the driver, not to measure precisely (E-14).
- [SINGLE-SOURCE] Independent SAE paper 2017-01-0901: CAN fuelling estimates "can provide relative fuel consumption trends but not accurate or precise fuel consumption rates" (E-15).
- [INFERRED] CAN is adequate for consumption trending and gross drains; slow siphoning of the running tank needs a dedicated level sensor. Reasoning: E-14 + E-15.

**Capacitive / ultrasonic fuel-level sensors (running tank)**
- [PROMOTIONAL] Omnicomm claims LLS 5 / LLS-Ex 5 "guarantee ... accuracy of 99.5% in all conditions"; LLS-Ex 5 "features additional explosion protection" (E-16). A reseller page lists ±1% (E-16b). No independent test found.
- [PROMOTIONAL] Vendor guidance: capacitive/ultrasonic relative error "only 1-2%"; ultrasonic (external, non-invasive) is sensitive to sensor adhesion and to sediment/water at the tank bottom; capacitive depends on tank height/shape and needs calibration; "each tank and each section should be equipped with a fuel level sensor" (E-17).
- [PROMOTIONAL] Installation burden: drilling and fitting a probe can take up to 4 hours per the search summary of a Teltonika blog (no quote returned) (E-12b).

**Compartment level / temperature probes (cargo)**
- [PROMOTIONAL] Technoton DUT-E 2Bio S7 wireless sensor per compartment (level, volume, temperature); Sudan tanker project reports dipstick-checked error "does not exceed 1%" (E-18).
- [SINGLE-SOURCE] Regulatory framing: OIML R 80 covers "electronic dipsticks in road tankers, volume conversion, tank inclination"; a UK national type-approval certificate (No. 3064) describes an electronic level sensor per compartment (0–3000 mm, 0.1 mm resolution, −20 to +60 °C per the search summary) (E-19).
- [PROMOTIONAL] Other products surfaced: Liquip Diptronic, Garnet SeeLeveL, Secu-Tech TORRIX/IntelliTank (up to 10 compartments, theft alerts), Civacon Autotemp (shell temperature), Emerson (E-63).

**Electronic seals, smart valves, manhole/API-coupler locks, geofenced unlock**
- [PROMOTIONAL] OPW SCS-400 "Sealed Parcel Delivery" (stated as to EN 15208 in the search summary): opening any compartment inlet/outlet breaks the electronic seal and is reported to a host that alerts by SMS/e-mail; uses a non-clonable iButton and flags out-of-sequence driver actions (E-2).
- [PROMOTIONAL] Secu-Tech SECU MultiTank SPD: "can monitor up to 48 sensors" — manlid tilt sensors (NAMUR), bottom-valve box, API-coupling sensors, live tracking and geofence e-mail alerts; upgradable to crossover and overfill prevention (E-5).
- [PROMOTIONAL] OPW/Civacon CivaCommand: an RFID "Smart Elbow" reads the receiving tank's tag and the system "will then only open the internal valve for the product compartment(s) matching" (E-1); it also blocks loading when retained product is detected (E-3). This addresses wrong-tank discharge and retained-product fraud more than en-route theft.
- [PROMOTIONAL] SICPA: all truck hatches/valves "sealed by GPS-tracked electronic locks permanently linked to the command center" (E-4).
- [PROMOTIONAL] Jointech (China): Bluetooth/GPS valve and hatch locks; JT709 "usually works as a cable slave ... connects with the master lock JT701" (E-6); a JT709Ex variant is listed by a third-party platform with IECEx/ATEX/GB 3836 certification (E-7); maker warns fit depends on valve type (search summary).
- [PROMOTIONAL] Nokē/SmartLock deck: API layer to "grant access when vehicle is in the geofence" (E-8). AVANTE e-seal: removal "immediately reported with both the geo-location and date-time" (E-53). Galileosky: tilt sensors on hatches + on-device geofences (E-9).
- [SINGLE-SOURCE] Regulatory precedent: Kenya's KRA required all transit petroleum/ethanol tankers to carry a RECTS "Efuel" seal by 30 June 2020 and in 2026 moved to a multi-vendor, user-owned e-seal framework covering "Electronic Fuel Seals for ... petroleum tankers" (E-10).
- **Limits** [SINGLE-SOURCE]: Nepal Oil Corporation fitted IOC-supplied security locks to its whole tanker fleet in 2018; the Kathmandu Post then ran "Anti-theft locks fail to stop fuel theft" and "Oil theft persists despite advanced locking system" (Dec 2018) — the search summary reports a 2,500-litre loss with the lock untouched and suspected insider/duplicate-key involvement (E-28). Key management and insider collusion defeat locks that lack independent level measurement.

**Flow meters**
- [SINGLE-SOURCE] Nigeria's government-level cargo-tracking concept (Antaser, 2023) relies on electromagnetic flow meters with remote data acquisition to make loaded tanker volumes available to authorities; the contract is contested and delayed (E-61).
- [DATA UNAVAILABLE] No source in this run on on-truck delivery metering or differential fuel-flow meters with accuracy figures. Searches: "tank truck compartment electronic dipstick level temperature measurement system ... Sening OR Bartec OR Timm"; "Scully OR Alfons Haar OR Bartec tank truck electronic system sealed delivery".
- [PROMOTIONAL] Bartec road-transport pages describe on-truck measurement with office link for "GPS tracking, product monitoring, e-ticketing" (E-59).

**Gantry / weighbridge integration**
- [DATA UNAVAILABLE] Nothing petroleum-specific was retrieved on terminal automation (bay assignment, preset batching, bill of lading). Search: "terminal automation system loading gantry weighbridge integration truck identification RFID driver card bill of lading tank truck loading". Only generic unmanned-weighbridge material surfaced (card validated, weight recorded against job, ERP export) (E-60).
- [SINGLE-SOURCE] Nigerian precedent: the Petroleum Equalisation Fund's "Project Aquila" tagged trucks (RFID per search summary) and tracked loadings depot-to-outlet; 2017 report describes "electronic tracking of fuel tankers across the country" (E-50). Status after PEF's absorption into NMDPRA not established here.

**AI dash and cargo cameras**
- [SINGLE-SOURCE] Dangote Transport (Aug 2026): real-time driver-monitoring control room at Ibese with live on-board cameras across "thousands" of trucks, "facilitated by technology partner Nova Tracks"; companion measures listed include speed limiters, immobilisers and facial-recognition devices (E-37).
- [SINGLE-SOURCE] Guardian (NG) reports FRSC saying crashes involving Dangote Cement trucks "declined by 56 per cent" between 2025 and 2026 (E-38). Safety outcome, not shrinkage.
- [PROMOTIONAL] Wialon/3RAG (Rwanda, 50+ tankers): cabin, road and trailer-cargo cameras were fitted to meet an oil customer's HSSE tender requirements; contract won; no theft metric (E-23).

**Driver ID**
- [PROMOTIONAL] iButton driver/authorisation key in OPW SCS-400 (E-2); RFID driver-card readers and trailer-ID sensors in a Wialon Iraq tanker project (search summary only; URL not captured) (E-58).

**Control-tower analytics**
- [SINGLE-SOURCE] Ghana NPA launched a Command Centre for Bulk Road Vehicles and an Electronic Cargo Tracking System in January 2020 to stop diversion; e-seals signal the centre on discharge at an unintended location (E-36).
- [SINGLE-SOURCE] Dangote's Ibese control room (E-37) is the closest Nigerian private-sector reference.

**E-waybill and reconciliation against station ATG**
- [PROMOTIONAL] Gilbarco Veeder-Root: delivery record produced electronically "within 15 minutes of the delivery being concluded", integrable with finance for reconciling oil-company billing (E-49).
- [PROMOTIONAL] Nigerian station-side players: Fuelmetrics (ATG-based Gensys; monitoring "in 34 states including the FCT") (E-44); Petrosoft SmartPump (MEA Energy rollout said to link tanker deliveries to outlets; AA Rano unmanned station) (E-47); Interswitch Wet Stock Management (E-48); Smartflow Technologies (Gilbarco channel partner, with Energy360) (E-46); Fuelfact (claims in-truck liquid-content tracking reconciled with tank deliveries) (E-45).
- [DATA UNAVAILABLE] No source on an electronic waybill standard for Nigerian road tankers. Searches: "NMDPRA trackers trucks marketers 2024 2025 ..."; "Fuelmetrics OR Petrosoft OR Smartflow Nigeria tanker delivery tracking truck-to-station reconciliation ...".

**Intrinsic safety / ATEX / IECEx**
- [PROMOTIONAL] Microlise: its MTU3 telematics unit has "full zone 2 ATEX certification"; trackers were traditionally installed "in compliance with the Energy Institute guidelines" and cut by an isolation switch during loading/discharge; competitors' units "need to be isolated when being filled" (E-20). Implication: a non-certified tracker goes dark exactly when product moves.
- [PROMOTIONAL] Zone logic from Ex-equipment makers: Zone 1 = explosive atmosphere "likely to occur in normal operation occasionally", including near filling/emptying equipment; only intrinsically safe devices inside Zone 0 (e.g. an in-tank level sensor) (E-21).
- [PROMOTIONAL] Ex-rated products seen: Omnicomm LLS-Ex 5 (E-16), Jointech JT709Ex (E-7), AVANTE "intrinsically safe e-seal" (E-53).
- [SINGLE-SOURCE] Reference documents identified but not read: Energy Institute "Petroleum road tankers: Recommendations for a standard method of inspection for a safe loading pass (SLP)" (March 2016); EI Model Code Part 15 (area classification) (E-22).
- [DATA UNAVAILABLE] ADR electrical requirements for tank vehicles and any Nigerian (NMDPRA/SON) Ex-certification rule for tanker electronics: not retrieved. Search: "ATEX IECEx intrinsically safe requirements electronics fuel tanker truck ADR zone telematics device"; "Energy Institute guidance electrical equipment road tankers ...".

### E2. Vendors and incumbents

- [DATA UNAVAILABLE] **Incumbent at MRS: none found.** Searches: "MRS Oil Nigeria truck tracking telematics vendor fleet management"; "Nigeria fuel tanker tracking fuel monitoring company petroleum marketers clients telematics". The only MRS item returned was MRS Oil Nigeria Plc's own page stating "an efficient fleet of some 1300 tanker trucks" (E-39) — entity: the listed company's site; no technology or vendor named. (Relevant to section B's 3,500-truck test.)
- [SINGLE-SOURCE] **Dangote Transport → Nova Tracks** (on-board cameras/control room) (E-37). Dangote refinery CNG trucks are described in press as GPS-enabled; vendor not named (search summary).
- [PROMOTIONAL] **TotalEnergies (Total Marketing & Services, Africa & Middle East) → MiX Telematics** (now part of Powerfleet — not sourced this run): case study cites ~4,500 heavy tankers (per search summary) and an "88.89% reduction in over‑speeding events" (E-25). Whether this covers TotalEnergies Marketing Nigeria specifically is not stated.
- [DATA UNAVAILABLE] NNPC Retail, Ardova, Conoil, Oando, 11Plc, Rainoil: no named telematics/e-seal vendor found. Search: "NNPC Retail OR TotalEnergies Marketing Nigeria OR Ardova OR Oando OR Conoil OR 11Plc OR Rainoil truck tracking e-seal fleet monitoring vendor case study"; plus the Fuelmetrics/Petrosoft/Smartflow query.
- [SINGLE-SOURCE] Regulator activity: NMDPRA said in May 2024 it was partnering major marketers to install trackers on product movement (E-51); earlier PEF "Project Aquila" (E-50); FG "tracking device" for trucks loading at depots, 2021 (Nairametrics, title only).
- [SINGLE-SOURCE] A market report names Cartrack Nigeria, Car Tracker Nigeria, PrimeTrack Telematics, Fenix Telematics and Otrac Telematics as major Nigerian fleet-management players (E-52). None is evidenced at an oil marketer.
- See Vendor table (31 entries).

### E3. Case studies with outcomes

| # | Where | Operator | Technology | Reported outcome | Tag / source |
|---|---|---|---|---|---|
| 1 | Africa & Middle East | Total Marketing & Services (~4,500 heavy tankers) | MiX Telematics driver/vehicle telematics | −88.89% over-speeding, −17.54% harsh braking/acceleration, −10% continuous-driving events, −7.44% km. No theft metric | [PROMOTIONAL] E-25 |
| 2 | Africa (country not named) | "African oil transportation company", 220 trucks | Wialon + Tazi360 + BICS SIMs, Ruptela trackers, tank level sensors | "reduce fuel consumption by 40 %", ~US$45,000/month saved | [PROMOTIONAL] E-24 |
| 3 | Rwanda/Tanzania | 3RAG, 50+ tankers | Tracker + cabin/road/cargo CCTV | Met HSSE tender, won contract; false claims reduced; no loss figure | [PROMOTIONAL] E-23 |
| 4 | South Africa | Vryheid Petroleum, 51 vehicles | Wialon (Tracking Africa), geofences, cameras | Fewer speeding fines; no fuel-loss figure | [PROMOTIONAL] E-27 |
| 5 | Kenya | Gmax (20 trucks), vendor Nebsam | In-tank Bluetooth fuel sensor + tracker (running tank) | Owner estimates Sh5,000–7,000 saved per trip; vendor claims ~50,000 vehicles fitted | [SINGLE-SOURCE] E-26 (figures from vendor/customer) |
| 6 | Sudan | Tanker operator (unnamed) | Technoton compartment sensors | Level error ≤1% vs dipstick | [PROMOTIONAL] E-18 |
| 7 | India | IOCL/BPCL/HPCL | GPS VTS, tamper-proof locks, later e-locking tenders | Govt: "no case reported so far of pilferage ... from the tank trucks provided with GPS system"; VTS "succeeded to a great extent"; vendor: route deviations "reduced considerably"; IOC officials: adulteration cases −80% in one city. Later parliamentary answers still report en-route pilferage cases | [SINGLE-SOURCE] E-29, E-33; [PROMOTIONAL] E-32 |
| 8 | Nepal | Nepal Oil Corporation, whole fleet | IOC-supplied security locks (keys at load/unload points) | **Negative result**: theft continued; 2,500 L lost with lock intact | [SINGLE-SOURCE] E-28 |
| 9 | Ghana | NPA (regulator) | Command centre + electronic cargo tracking/e-seals (Rock Africa named) | No measured outcome found; press cites ~US$200m losses as the rationale (title only) | [SINGLE-SOURCE] E-36 |
| 10 | Mexico | Pemex / federal government | Mixed crackdown; 2025 QR + GPS mandate | Stolen volume "1.8mn bl in 2019 from over 20.4mn bl in 2018" — not attributable to tracking; GPS rollout stalled 2026 | [SINGLE-SOURCE] E-35 |
| 11 | Unstated | Unnamed fleet | Galileosky e-sealing | Vendor claims 100% integrity control; ">100 litres per trip" theft before | [PROMOTIONAL] E-9 |

- [INFERRED] No independent, before/after, litres-lost study for a road-tanker fleet was found anywhere. Every quantified result is vendor- or operator-reported, and the two strongest tanker references (Total/MiX, Dangote) measure safety, not shrinkage. Reasoning: rows 1–11.
- [DATA UNAVAILABLE] Nigeria-specific measured outcome for any marketer; Petrobras/Ecopetrol; South African tanker smart-lock result. Searches: "Pemex OR Petrobras OR Ecopetrol tanker trucks GPS electronic seals fuel theft ..."; "South Africa fuel tanker fleet telematics case study fuel theft reduction ...".

### E4. Indicative public pricing

- See Pricing table. All are list/marketplace asking prices or third-party estimates. [PROMOTIONAL] throughout.
- [DATA UNAVAILABLE] No public price for tanker-grade SPD systems (OPW SCS-400, Secu-Tech), Ex-rated e-locks, compartment probes, or any Nigerian fleet platform subscription. No KRA e-seal tariff ("no price ceiling or published tariff" per search summary of East African coverage). Searches: "fuel tanker smart lock price e-seal GPS tracker price fuel level sensor price USD per unit"; "vehicle tracker price Nigeria naira installation monthly subscription fuel sensor fleet 2025"; "AI dash cam price per vehicle monthly subscription ...".
- [INFERRED] Consumer-grade Nigerian tracker prices (₦24k–₦70k) are not a proxy for an Ex-rated, multi-sensor tanker kit; budget must come from vendor quotes. No currency conversions are made here because no exchange rate was sourced.

---

## 2. Vendor table

All rows SNIPPET-ONLY. "URL" = URL seen in search results (official where marked). "Clients" = only what the snippet named.

### (a) Nigerian / African

| Vendor | HQ | Product | Relevance to tanker shrinkage | Named clients | Source |
|---|---|---|---|---|---|
| Nova Tracks | Nigeria (not confirmed) | On-board live camera system, control-room feed | Driver/cargo video, control tower | Dangote Transport | E-37 (official URL not captured) |
| Concept Nova | Nigeria | Vehicle tracking, Delivery Management, Fuel Control System, FleeTrak FMA (5–5,000 vehicles) | Running-tank pilferage; fleet admin | Sectors only ("Oil and Gas"); no marketer named | E-40 |
| Fenix Telematics | Nigeria (est. 2011) | GPS tracking, fleet monitoring | Baseline telematics | None named | E-41 |
| Netsach Ltd | Nigeria | "SercAM" tracking/security with anti-manipulation sensors (German technology) | Tanker tracking | None named; pitched alongside NNPC haulage system | E-42 |
| Citracks Telematics (C & I Leasing) | Nigeria | Tracking; marine fuel meters with Ascenz; says tanker compartments can be monitored | Compartment monitoring claim | None named | E-43 |
| Fuelmetrics | Nigeria | Station automation, ATG-based Gensys | Station-side reconciliation | None named; "34 states including the FCT" | E-44 |
| Fuelfact | Nigeria | In-truck liquid-content sensors + station metering/payments | Truck-to-tank reconciliation claim | None named | E-45 |
| Smartflow Technologies | Lagos (est. 2009) | Flow/level automation, remote fuel monitoring; Gilbarco channel partner; Energy360 analytics | ATG/wet-stock, loss analytics | "nearly 30 clients" unnamed | E-46 (gilbarco.com/mea) |
| Petrosoft (SmartPump) | Not captured | Station automation, ATG, logistics link | Delivery-to-outlet reconciliation | MEA Energy, AA Rano | E-47 |
| Interswitch | Nigeria | Wet Stock Management (IoT) | Station-side stock/delivery reports | None named | E-48 (interswitchgroup.com/products/wet-stock, official) |
| Car Tracking Nigeria; Cartrack Nigeria; PrimeTrack; Otrac | Nigeria | Fleet tracking / fuel monitoring | Baseline telematics | None named | E-52 |
| Antaser Nigeria Ltd | Nigeria | Govt cargo-tracking concession with electromagnetic flow meters | Loaded-volume data to authorities (contested) | Federal Government (2023) | E-61 |
| Nebsam Digital Solutions | Kenya | Bluetooth in-tank fuel sensor + tracker + app | Running-tank theft | Gmax; "more than 70 client companies" | E-26 |
| Tazi360 (with BICS) | Not captured | Wialon integrator, tank level sensors, Sage integration | Tanker fleet fuel control | Unnamed African oil transporter (220 trucks) | E-24 |
| Tracking Africa | South Africa | Wialon-based tracking, cameras, geofences | Tanker fleet security | Vryheid Petroleum | E-27 |
| Cartrack (Karooooo) | South Africa | Telematics + MiFleet fuel-receipt reconciliation; claims "up to 30%" fuel-cost cut | Running-tank fraud | None named | E-57 (cartrack.co.za, official) |
| MiX Telematics | South Africa | Fleet/driver telematics | Tanker safety; incumbent at a peer group | Total Marketing & Services; SSF (Tanzania, 203 trucks) | E-25 (mixtelematics.com, official) |
| Rock Africa | Ghana | E-seals reporting to NPA command centre | Regulator-run diversion control | Ghana NPA (per critical press) | E-36 |
| KRA-approved RECTS e-seal vendors (15; names seen: Rivercross Tracking, Safetrac, Savannah Springs Technology, Smart Watch Solutions/PIS, Track and Trace, Autotronix Telematics, Quartix Telematics) | Kenya | Customs e-seals incl. e-fuel seals | Proven regional tanker e-seal supply base | KRA framework | E-10 (kra.go.ke, official) |

### (b) International

| Vendor | HQ | Product | Relevance to tanker shrinkage | Named clients | Source |
|---|---|---|---|---|---|
| OPW / Civacon (Dover) | USA | SCS-400 Sealed Parcel Delivery; CivaCommand; Autotemp | Electronic seal on all inlets/outlets, valve interlock, retained-product check | None named | E-1, E-2, E-3 (opwglobal.com, official) |
| Secu-Tech | Austria (not confirmed) | SECU MultiTank SPD, ValveBox, TORRIX/IntelliTank, crossover/overfill | SPD, manlid/bottom-valve sensing, compartment level | None named | E-5 |
| SICPA | Switzerland (not confirmed) | Fuel-integrity e-seals + command centre | Government-grade hatch/valve e-locks | None named in snippet | E-4 (sicpa.com, official) |
| Jointech | China | JT701 master lock, JT709/JT709Ex slave locks, JT802 valve lock | Low-cost valve/hatch e-locks, Ex variant | None named | E-6, E-7 |
| AVANTE | USA (not confirmed) | Intrinsically safe e-seal, compartment level, geofence alerts | Manhole/control-panel sealing | None named | E-53 (avantetech.com) |
| Nokē / SmartLock | Not captured | Bluetooth smart locks with geofence API | Geofenced unlock | None named | E-8 |
| Galileosky | Not captured | Programmable trackers as sealing controller | E-sealing, on-device geofences | Unnamed | E-9 (galileosky.com, official) |
| Omnicomm | Not captured | LLS 5 / LLS-Ex 5 capacitive sensors | Running-tank (and Ex) level sensing | None named | E-16 |
| Technoton | Not captured | DUT-E 2Bio S7 compartment sensors; fuel-tank monitoring | Compartment level/temperature | Unnamed Sudan operator | E-13, E-18 (jv-technoton.com, official) |
| Teltonika | Lithuania (not confirmed) | Trackers (FMB125, FMC650), CAN adapters | Telematics hardware layer | — | E-12 (teltonika-gps.com, official) |
| Gurtam (Wialon) | Not captured | Telematics platform via local integrators | Platform layer; several African tanker references | via partners (3RAG, Vryheid Petroleum) | E-23, E-24, E-27 (wialon.com, official) |
| Ruptela | Not captured | FM-Eco4+ S trackers | Hardware in case #2 | — | E-24 |
| Bartec | Germany (not confirmed) | On-truck measurement, e-ticketing, leakage detection | Delivery measurement | None named | E-59 (bartec.com, official) |
| Microlise | UK | MTU3 telematics, Zone 2 ATEX | Tracker that stays live during loading/discharge | None named | E-20 (microlise.com, official) |
| Gilbarco Veeder-Root | USA (not confirmed) | ATG, delivery validation | Station-side reconciliation | None named | E-49 |
| Liquip; Garnet; Emerson | Not captured | Compartment level gauges | Cargo level | None named | E-63 |

---

## 3. Pricing table

All SNIPPET-ONLY, asking prices, not transaction prices. No conversions.

| Item | Price as shown | Market / seller | Notes | Source |
|---|---|---|---|---|
| GPS tracker, Teltonika FMB125 | ₹ 2,850/Piece | India, IndiaMART | Hardware only | E-54 |
| GPS tracker, AIS-140 type | ₹ 3,500/Piece | India, IndiaMART | | E-54 |
| Fuel level sensor, 700 mm diesel probe | ₹ 5,000/Piece | India, IndiaMART | | E-54 |
| Fuel level sensor, Bluetooth | ₹ 7,500/Piece | India, IndiaMART | | E-54 |
| Fuel level sensor, Omnicomm | ₹ 9,500/Piece | India, IndiaMART | | E-54 |
| Fuel sensor + GPS tracker bundle | $85 (2–499 pcs); $55 (500+) | Alibaba | | E-54 |
| Tracker with RS485 fuel sensor | $35.10 (2–99); $27 (500+) | Alibaba | | E-54 |
| E-lock (Tracalogic) / GPS container padlock | ₹ 10,000/Piece | India, IndiaMART | Not Ex-rated | E-54 |
| Jointech GPS padlock e-seal | ₹ 15,000/Piece | India, IndiaMART | Not Ex-rated | E-54 |
| Basic fleet GPS tracker | ₦30,000–₦39,000; one at ₦24,000 | Nigeria, Jumia | Consumer grade | E-56 |
| Hybrid tracker with fuel capability | ₦70,000 one-time + 1–5 yr subscription | Nigeria, Pulse.ng roundup (2025) | Vendor not captured | E-56 |
| 3G GPS tracking camera | ₦150,000 | Nigeria, Pulse.ng roundup (2025) | | E-56 |
| E-seal cost burden to transporter | "up to Sh65,000" | Kenya (KTA complaint, per search summary) | Basis (per unit/period) not stated | E-11 |
| AI dash cam (Surfsight AI-12) | $375 hardware + $30/month per vehicle | US reseller | | E-55 |
| Dash cam (Nexar Fleets) | $159.95–$359.95 hardware; $14.99–$24.99 per vehicle / month | US vendor page | | E-55 |
| Samsara CM34 dual-facing | ~ $630 per vehicle per year (est.) | US, review site | Third-party estimate | E-55 |
| Video telematics software range | $25 to $75 per vehicle, per month | US, review site | | E-55 |
| GPS telematics plan (Azuga) | $25–$35 per vehicle per month | US, secondary review | | E-55 |
| Tanker SPD system, Ex e-lock, compartment probes, Nigerian platform fee | DATA UNAVAILABLE | — | Quotes required | — |

---

## 4. Sources

Access date for all: 2026-12-02. Fetched: **SNIPPET-ONLY** for every row. "n/c" = not captured.

| id | URL | Publisher | Pub. date | Verbatim excerpt (as returned by search tool; unverified against page) | Fetched |
|---|---|---|---|---|---|
| E-1 | https://www.opwglobal.com/news/news-and-press-releases/post/2021/02/11/how-tank-truck-tech-is-advancing-fuel-delivery | OPW (vendor) | 2021-02-11 | "CivaCommand will then only open the internal valve for the product compartment(s) matching the RFID tag indicated product." | SNIPPET-ONLY |
| E-2 | https://www.opwglobal.com/products/emea/transportation-products/electrical-tank-truck/opw-sealed-parcel-delivery-system-scs-400/opw-sealed-parcel-delivery-system-scs-400 | OPW (vendor) | n/c | "If any of the compartment inlets or outlets are opened the electronic seal will be broken, system will immediately report to the host system which can send out alerts via SMS and/or e-mail should this event be unauthorised." | SNIPPET-ONLY |
| E-3 | https://www.opwglobal.com/news/news-and-press-releases/post/2021/07/15/civacommand-a-significant-advancement-in-retained-product-monitoring | OPW (vendor) | 2021-07-15 | "If any retained product is detected CivaCommand will not permit loading and will note the specific truck compartment and fuel type that is affected." | SNIPPET-ONLY |
| E-4 | https://www.sicpa.com/expertise/revenue-mobilisation-and-conformity/fuel-integrity-solutions/e-seals-solution | SICPA (vendor) | n/c | "all truck and railcar hatches/valves sealed by GPS-tracked electronic locks permanently linked to the command center" | SNIPPET-ONLY |
| E-5 | https://secutech.www08.perfectnet.at/en/products/diebstahlschutzsystem/secu-multi-tank-spd | Secu-Tech (vendor; staging-style host) | n/c | "The SECU MultiTank SPD System can monitor up to 48 sensors." | SNIPPET-ONLY |
| E-6 | https://www.alibaba.com/product-introduction/Tanker-Truck-Liquid-Web-Cargo-Transit_1601026350062.html (URL ATTRIBUTION UNCERTAIN; may be a made-in-china.com Jointech listing) | Marketplace listing (vendor) | n/c | "This Tank Fuel Discharge smart Bluetooth lock, model JT709, usually works as a cable slave, without a SIM card built in, but connects with the master lock JT701" | SNIPPET-ONLY |
| E-7 | https://docs.plaspy.com/devices/jointech/jt709ex | Plaspy (third-party platform) | n/c | No verbatim fragment returned; summary: explosion-proof lock with IECEx, ATEX, GB 3836 listed | SNIPPET-ONLY |
| E-8 | https://www.slideshare.net/JohanvanSteijn/fuel-transport-security | SlideShare deck (vendor) | n/c | "Available API Software integration layer available in order to triangulate location and grant access when vehicle is in the geofence." | SNIPPET-ONLY |
| E-9 | https://galileosky.com/company/news/kopiya-rtk-positioning-without-a-separate-controller-2-cm-accuracy-and-major-cost-savings-on-mining-equipment.html (URL ATTRIBUTION UNCERTAIN; slug does not match topic) | Galileosky (vendor) | June 2026 per search summary | "The device autonomously determines whether the vehicle is within a geofence and applies the corresponding control logic, without requiring constant connection to a server." | SNIPPET-ONLY |
| E-10 | https://www.kra.go.ke/news-center/public-notices/791-roll-out-of-regional-electronic-cargo-tracking-seals ; https://www.kra.go.ke/news-center/public-notices/2358-pre-qualification-of-vendors-for-supply,-operation,maintenance-and-managed-services-of-electronic-seals-through-a-multi-vendor-framework ; https://www.kra.go.ke/news-center/public-notices/2393-approved-vendors-for-the-electronic-monitoring-and-tracking-of-goods-under-customs-control-and-transition-to-the-multi-vendor-user-owned-framework | Kenya Revenue Authority (regulator) | 2020; 2026 | "All Petroleum and Ethanol Tankers conveying transit and SCT cargo MUST be fitted with a RECTS Efuel by 30th June 2020." / "Electronic eSeals and Electronic Fuel Seals for cargo trucks and petroleum tankers under Customs control" / "the vendor will be jointly and severally liable for goods lost in transit" (which notice carries which fragment: not confirmed). Vendor names from secondary report https://streamlinefeed.co.ke/news/kra-approves-15-vendors-as-cargo-e-seal-system-goes-user-owned (URL ATTRIBUTION UNCERTAIN) | SNIPPET-ONLY |
| E-11 | https://nation.africa/kenya/business/where-did-kra-s-13-000-cargo-tracking-seals-go-transporters-demand-answers-5662128 | Nation (Kenya) | 2026 (n/c) | No verbatim fragment; summary: transporters face new costs of "up to Sh65,000" | SNIPPET-ONLY |
| E-12 | https://www.teltonika-gps.com/solutions/fuel-saving | Teltonika (vendor) | n/c | "CAN data ensures higher fuel monitoring accuracy, as it relies on native vehicle data rather than third-party sensors that require calibration for each vehicle's tank." | SNIPPET-ONLY |
| E-12b | https://www.teltonika-gps.com/blog/fuel-control-what-solution-to-choose | Teltonika (vendor) | n/c | "the time required to install a fuel level sensor and drill in the fuel tank can reach up to 4 hours" (URL ATTRIBUTION UNCERTAIN) | SNIPPET-ONLY |
| E-13 | https://jv-technoton.com/fuel-tank-monitoring/ | Technoton (vendor) | n/c | "Some vehicles might have corrupted, missing or encrypted messages on J1939 bus." | SNIPPET-ONLY |
| E-14 | https://help.mapon.com/en/articles/626025-how-is-fuel-consumption-calculated | Mapon (vendor docs) | n/c | "up to 15% measurement error" | SNIPPET-ONLY |
| E-15 | https://saemobilus.sae.org/content/2017-01-0901 | SAE International | 2017 | "can provide relative fuel consumption trends but not accurate or precise fuel consumption rates" | SNIPPET-ONLY |
| E-16 | https://prnewswire.com/news-releases/omnicomm-launches-next-generation-adaptable-fuel-level-sensors-with-99-5-guaranteed-accuracy-300939033.html | PR Newswire / Omnicomm (vendor) | Oct 2019 (>24 months — possibly stale) | "OMNICOMM LLS 5 and OMNICOMM LLS-Ex 5 guarantee unprecedented fuel measurement accuracy of 99.5% in all conditions." / "OMNICOMM LLS-Ex 5 features additional explosion protection and is designed for use in equipment operating in potentially hazardous areas." | SNIPPET-ONLY |
| E-16b | https://galooli.atlassian.net/wiki/spaces/KP/pages/2429617277/Omnicomm+LLS+Fuel+Capacitive+Sensor | Galooli (reseller docs) | n/c | "Inaccuracy for measuring the level: ±1%" | SNIPPET-ONLY |
| E-17 | https://docs.navixy.com/expert-center/types-of-fuel-level-sensors (URL ATTRIBUTION UNCERTAIN) | Navixy (vendor docs) | n/c | "capacitive and ultrasonic fuel sensors have a significantly lower relative error of only 1-2%" / "for maximum accuracy each tank and each section should be equipped with a fuel level sensor" | SNIPPET-ONLY |
| E-18 | https://jv-technoton.com/cases/telematics-for-petroleum-product-transportation-fuel-monitoring-in-tanker-truck-compartments/ | Technoton (vendor) | n/c (PDF path suggests 2026-07) | "error does not exceed 1%" | SNIPPET-ONLY |
| E-19 | https://www.oiml.org/en/files/pdf_r/r080-p-e17.pdf ; https://assets.publishing.service.gov.uk/media/69b2b52bc9de29c35c1258f5/UK-National-Type-Approval-Certificate-3064.pdf | OIML; UK Government | 2017 (R 80 ed., from filename); n/c | "electronic dipsticks in road tankers, volume conversion, tank inclination" | SNIPPET-ONLY |
| E-20 | https://www.microlise.com/blog/microlises-tracking-solution-accredited-for-petrochemical-safe-working/ | Microlise (vendor) | n/c | "full zone 2 ATEX certification" / "need to be isolated when being filled or when making fuel deliveries" / "in compliance with the Energy Institute guidelines" | SNIPPET-ONLY |
| E-21 | https://www.phoenixcontact.com/en-ie/certifications-and-approvals/explosion-protection ; https://pepperl-fuchs.com/usa/en/35087.htm (URL ATTRIBUTION UNCERTAIN between the two) | Phoenix Contact / Pepperl+Fuchs (Ex-equipment makers) | n/c | "an explosive gas atmosphere is likely to occur in normal operation occasionally" / "a device marked 1G and Ga is suitable for hazardous zone 0 and therefore also for all other gas zones" | SNIPPET-ONLY |
| E-22 | https://www.energyinst.org/?a=10197 (exact record URL n/c) ; https://www.hse.gov.uk/Electricity/Standards.htm | Energy Institute; UK HSE | March 2016 | "Petroleum road tankers: Recommendations for a standard method of inspection for a safe loading pass (SLP)" / "Energy Institute Model Code Of Safe Practice, Part 1 (IP1) 2010 Electrical Safety Code" | SNIPPET-ONLY |
| E-23 | https://wialon.com/en/case-studies/fleet-video-telematics-for-fuel-tankers | Gurtam/Wialon (vendor) | n/c | "3RAG Company Ltd is one of the leading bulk fuel transporters in Rwanda with a fleet of over fifty trucks." / "met all the tender requirements and won the desired contract" | SNIPPET-ONLY |
| E-24 | https://wialon.com/en/case-studies/monitoring-oil-transport-vehicles-in-africa ; https://wialon.com/en/blog/wialon-to-streamline-oil-transport-monitoring-in-africa | Gurtam/Wialon (vendor) | n/c | "reduce fuel consumption by 40 % and started saving approximately $ 45,000 every month" | SNIPPET-ONLY |
| E-25 | https://mixtelematics.com/us/resources/case-studies/total ; https://www.casestudies.com/company/mix-telematics/case-study/huge-results-for-total-marketing-services-in-africa | MiX Telematics (vendor); casestudies.com | n/c | "an 88.89% reduction in over‑speeding events and a 7.44% reduction in kilometres driven, contributing to a strong decrease in tanker accidents" | SNIPPET-ONLY |
| E-26 | https://www.standardmedia.co.ke/business/shipping-logistics/article/2001547747/transporters-turn-to-tech-to-stop-fuel-theft | The Standard (Kenya) | May 2026 per search summary | "The system combines a fuel level sensor installed in the tank, a vehicle tracking unit, and a mobile monitoring platform." | SNIPPET-ONLY |
| E-27 | https://wialon.com/en/case-studies/monitoring-fuel-trucks-in-southern-africa ; https://blog.gurtam.com/storage/case/64ba6ad9d3a66/monitoring-fuel-trucks-south-africa-use-case-en.pdf | Gurtam/Wialon (vendor) | n/c | "Vryheid Petroleum's fleet consists of 51 vehicles." | SNIPPET-ONLY |
| E-28 | https://kathmandupost.com/money/2018/12/03/anti-theft-locks-fail-to-stop-fuel-theft ; https://kathmandupost.com/money/2018/12/15/oil-theft-persists-despite-advanced-locking-system ; https://kathmandupost.com/money/2018/07/16/noc-completes-locking-system-on-tanker-fleet | The Kathmandu Post | 2018-12-03; 2018-12-15; 2018-07-16 (>24 months — possibly stale) | Titles only: "anti theft locks fail to stop fuel theft" / "oil theft persists despite advanced locking system" / "noc completes locking system on tanker fleet" | SNIPPET-ONLY |
| E-29 | https://eparlib.sansad.in/bitstream/123456789/539564/1/39588.pdf ; https://eparlib.sansad.in/bitstream/123456789/523205/1/23637.pdf (which PDF carries which fragment: not confirmed) | Lok Sabha (India) parliamentary answers | c. 2009 and earlier (n/c; stale) | "there is no case reported so far of pilferage of product from the tank trucks provided with GPS system" / "has succeeded to a great extent to curb the malpractices" | SNIPPET-ONLY |
| E-30 | https://www.bharatpetroleum.in/pdf/tender-document-vts-955e0d.pdf ; https://www.bharatpetroleum.in/pdf/annexure-v-technical-scopespecificationssla-3f4565.pdf | Bharat Petroleum (primary, tender) | 2020 per search summary | "BPCL has about 13,250 existing tank lorries operating at present and around 2,500 tank lorries shall be inducted during next five years." / "BPC Supply points and all Retail outlets/consumers geo fence areas shall be mapped in VTS system as per BPCL requirements." | SNIPPET-ONLY |
| E-31 | https://www.scribd.com/document/502719294/TechBid-1-1 ; https://www.tenderdetail.com/Indian-Tenders/TenderNotice/19863858/962b0594b48bcd14196626208dc1f91e | Scribd upload of IOCL tender; TenderDetail | 2018-19; 2019 | "Centralized vehicle tracking and management system (CVTMS) as a Managed Service in OPEX model for Tank Trucks under contract of IOCL for a period of five years" / "design, development, deployment, maintenance, operation, and complaint redressal of e-locking system on contracted tank trucks" | SNIPPET-ONLY |
| E-32 | https://www.scribd.com/document/249234920/caseStudy-IOCL-0 | CMC Ltd case study (vendor) via Scribd | n/c (stale) | "is now able to monitor unauthorised halts after the implementation of VTS and since then route deviations have reduced considerably" | SNIPPET-ONLY |
| E-33 | https://fuelsandlubes.com/knowledge-base/ioc-brings-down-fuel-adulteration-cases-by-80 | Fuels & Lubes (trade press) | undated | Title: "IOC brings down fuel adulteration cases by 80%" | SNIPPET-ONLY |
| E-34 | https://business-standard.com/article/economy-policy/petrol-pump-chip-scam-a-password-to-fill-up-fuel-tanks-at-retail-outlets-117122000238_1.html | Business Standard (India) | 2017-12-20 (from URL; stale) | "the tankers carrying fuel from terminals to dealer outlets would not just have global positioning system (GPS) tracking but also an electronic key (e-key)" | SNIPPET-ONLY |
| E-35 | https://www.argusmedia.com/es/news-and-insights/latest-market-news/2735286-mexico-rolls-out-qr-gps-rules-for-fuel-trucks ; https://www.argusmedia.com/es/news-and-insights/latest-market-news/2046742-mexico-cut-fuel-theft-by-90pc-in-2019-pemex | Argus Media | Sept 2025; 2020 | "they must install GPS systems within 30 business days" / "1.8mn bl in 2019 from over 20.4mn bl in 2018" | SNIPPET-ONLY |
| E-35b | https://mexicosolidarity.com/anti-fuel-theft-program-stalled/ | Mexico Solidarity (advocacy media — low tier) | March 2026 | "The distribution of stickers has been staggering, but the distribution of GPS devices is even worse." | SNIPPET-ONLY |
| E-36 | https://www.myjoyonline.com/npa-launches-electronic-cargo-tracking-system-to-clamp-down-on-illicit-fuel-diversion/ ; https://www.myjoyonline.com/the-gh3bn-lie-government-pays-hundreds-of-millions-to-company-despite-false-claims-about-its-work/ ; https://www.ghanaweb.com/GhanaHomePage/business/NPA-moves-to-curb-US-200m-losses-with-digital-cargo-tracking-scheme-839545 | MyJoyOnline; GhanaWeb | Jan 2020; n/c | Titles only: "npa launches electronic cargo tracking system to clamp down on illicit fuel diversion" / "NPA moves to curb US 200m losses with digital cargo tracking scheme" | SNIPPET-ONLY |
| E-37 | https://www.thisdaylive.com/2026/08/22/dangote-transport-unveils-novel-real-time-driver-monitoring-control-room/ ; https://businesspost.ng/auto/dangote-launches-real-time-driver-monitoring-control-room/ | ThisDay; Business Post | 2026-08-22 | "facilitated by technology partner Nova Tracks" | SNIPPET-ONLY |
| E-38 | https://guardian.ng/?p=2855387 | The Guardian (Nigeria) | 2026 (n/c) | "road crashes involving trucks belonging to the Dangote Cement Plc declined by 56 per cent" | SNIPPET-ONLY |
| E-39 | https://www.mrsoilnigplc.net/businessunits/os.html | MRS Oil Nigeria Plc (own site) | undated | "an efficient fleet of some 1300 tanker trucks" | SNIPPET-ONLY |
| E-40 | https://www.thisdaylive.com/2018/09/27/concept-nova-unveils-comprehensive-it-solution-for-fleet-managers/ | ThisDay | 2018-09-27 (stale) | "The solutions include a Vehicle Tracking System, Delivery Management System, Fuel Control System and FleeTrak Fleet Management Application (FMA)." | SNIPPET-ONLY |
| E-41 | https://businessday.ng/news/article/fenix-telematics-holds-ground-in-nigerias-growing-mobility-technology-sector/ | BusinessDay | n/c | No verbatim fragment; summary: established in Nigeria in 2011, GPS tracking and fleet monitoring | SNIPPET-ONLY |
| E-42 | https://leadership.ng/petrol-tracking-solution-enters-nigerian-market/ ; https://businessday.ng/?p=98878 (URL ATTRIBUTION UNCERTAIN for quote) | Leadership; BusinessDay | n/c (likely stale) | "we have an average of about 5,000 tankers involved in wet cargo haulage" | SNIPPET-ONLY |
| E-43 | https://clone.businessday.ng/?p=101113 (URL ATTRIBUTION UNCERTAIN) | BusinessDay | n/c (likely stale) | "every compartment of the tanker can be monitored to ensure that the product is not tampered with" | SNIPPET-ONLY |
| E-44 | https://nairametrics.com/2022/07/14/fuelmetrics-launches-gensys-solution-for-fuel-monitoring-control/ ; https://businessday.ng/?p=1084257 (URL ATTRIBUTION UNCERTAIN for "34 states") | Nairametrics; BusinessDay | 2022-07-14 (stale); n/c | "34 states including the FCT" | SNIPPET-ONLY |
| E-45 | https://www.tekedia.com/fuelfact-provides-revenue-assurance-in-downstream-oil-gas-sector/ | Tekedia (investor-affiliated; promotional) | n/c | "Fuelfact, a Tekedia Capital portfolio company, is a leader in measurement, metering and payment in the downstream sector of oil and gas." | SNIPPET-ONLY |
| E-46 | https://www.gilbarco.com/mea/blog/distributor-focus-smartflow-technologies ; https://www.techloy.com/energy360-data-analytics-fuel-technology/ | Gilbarco (vendor); Techloy | n/c | No verbatim fragment; summary: Lagos, founded 2009, "nearly 30 clients" | SNIPPET-ONLY |
| E-47 | https://businessday.ng/companies/article/mea-energy-deploys-smartpump-tech-to-automate-fuel-retail-across-nigeria-2/ ; https://allafrica.com/stories/202601070460.html | BusinessDay; allAfrica | n/c; 2026-01-07 | "an end-to-end retail automation platform designed specifically for fuel stations" | SNIPPET-ONLY |
| E-48 | https://interswitchgroup.com/products/wet-stock/ | Interswitch (vendor) | n/c | No verbatim fragment; summary: 24/7 IoT live data, auto-generated stock, consumption and delivery reports | SNIPPET-ONLY |
| E-49 | https://www.gilbarco.com/mea/sites/gilbarco.com.mea/files/pdfs/NEW-B2B-Commercial-Solution-Booklet-MEA.pdf | Gilbarco Veeder-Root (vendor) | n/c | "within 15 minutes of the delivery being concluded" | SNIPPET-ONLY |
| E-50 | https://sweetcrudereports.com/how-we-are-deploying-technology-to-check-product-diversion-reform-downstream-pefmb | SweetCrude Reports | 2017 per search summary (stale) | "with the commencement of electronic tracking of fuel tankers across the country, tagged 'Project Aquilla'" | SNIPPET-ONLY |
| E-51 | https://allafrica.com/stories/202405160690.html | allAfrica (syndicated Nigerian press) | 2024-05-16 (>24 months — possibly stale) | "The Authority Chief Executive (ACE) of NMDPRA, Engr Farouk Ahmed, who briefed newsmen after a meeting with the major marketers" | SNIPPET-ONLY |
| E-52 | https://www.kenresearch.com/industry-reports/nigeria-fleet-management-analytics-market | Ken Research (market-report vendor) | n/c | No verbatim fragment; summary lists Cartrack Nigeria, Car Tracker Nigeria, PrimeTrack Telematics, Fenix Telematics, Otrac Telematics | SNIPPET-ONLY |
| E-53 | https://www.avantetech.com/?p=8286 | AVANTE (vendor) | n/c | "any attempt to remove the seal will be immediately reported with both the geo-location and date-time" | SNIPPET-ONLY |
| E-54 | https://m.indiamart.com/tracalogicopc/gps-tracking-device.html ; https://m.indiamart.com/thetrackinghub/fuel-sensor.html ; https://m.indiamart.com/maptronicztechnologies/fuel-level-sensor.html ; https://www.alibaba.com/product-introduction/Logistic-GPS-Tracking-with-Fuel-Sensor_1601322425157.html ; https://www.alibaba.com/product-introduction/Remote-Fuel-Monitoring-management-Systems-Dispenser_1600440674598.html (which listing carries which price: not confirmed) | IndiaMART / Alibaba marketplace listings | undated | "₹ 9,500/Piece" / "₹ 2,850/Piece" / "₹ 15,000/Piece" / "₹ 10,000/Piece" / "₹ 5,000/Piece" / "₹ 7,500/Piece" / "₹ 3,500/Piece"; USD tiers as summarised | SNIPPET-ONLY |
| E-55 | https://fleet.getnexar.com/ ; https://fleetmarketplace.hubinternational.com/en/products/surfsight-video-telematics-215/ ; https://www.expertmarket.com/dash-cams/best-professional-dash-cams-for-fleets ; https://www.expertmarket.com/fleet-management/what-is-video-telematics | Nexar (vendor); HUB marketplace; Expert Market (review site) | n/c (2026 guides) | "Fleet software subscription $14.99–$24.99 per vehicle / month" / "Monthly Subscription - $30/month per vehicle; Camera Hardware - $375 per vehicle, one-time cost" / "estimated costs averaging around $630 per vehicle, per year (or roughly $52.50 per month)" / "around $25 to $75 per vehicle, per month" | SNIPPET-ONLY |
| E-56 | https://www.jumia.com.ng/slp/fleet-gps-tracker/ ; https://www.pulse.ng/story/tech-tools-to-track-your-cars-and-prevent-theft-2025052811340403806 | Jumia Nigeria (marketplace); Pulse Nigeria | undated; 2025-05-28 (from URL) | "₦ 30,000" / "₦ 24,000" (Jumia); ₦70,000 and ₦150,000 figures summarised, no verbatim fragment | SNIPPET-ONLY |
| E-57 | https://choose.cartrack.co.za/facebook-fuel-management-facebook ; https://cartrack.co.za/blog/how-to-prevent-fuel-theft-in-your-truck-fleet | Cartrack (vendor) | n/c | "Combat Fuel Theft & Fraud With Automated Risk Alerts That Will Slash Fuel Costs By Up To 30% For Your Business" | SNIPPET-ONLY |
| E-58 | wialon.com case study — exact URL not captured | Gurtam/Wialon (vendor) | n/c | No verbatim fragment; summary: Iraq oil-tanker fleet, Galileosky 10 + Teltonika FMC650, RFID driver ID, "zero thefts" claimed | SNIPPET-ONLY |
| E-59 | https://bartec.com/products-solutions/road-transport-solutions | Bartec (vendor) | n/c | "two-way data communication between the road tanker and office enables features such as GPS tracking, product monitoring, e-ticketing, updates, and more" | SNIPPET-ONLY |
| E-60 | https://www.scribd.com/document/636212099/Unmanned-SOP ; https://www.mt.com/us/en/home/library/know-how/transport-logistics/automate-your-truck-scale.html (URL ATTRIBUTION UNCERTAIN) | Scribd upload; Mettler-Toledo (vendor) | n/c | "The card number is checked for validity in the PC application" | SNIPPET-ONLY |
| E-61 | https://allafrica.com/stories/202407170114.html ; https://leadership.ng/executive-order-antaser-nigeria-denies-hijacking-cargo-tracking-scheme | allAfrica; Leadership | 2024-07-17; n/c | "electromagnetic flow meters with remote data acquisition" | SNIPPET-ONLY |
| E-62 | https://www.businessdailyafrica.com/bd/corporate/shipping-logistics/fuel-truckers-to-install-gps-trackers-in-proposed-regulations-5520080 | Business Daily (Kenya) | n/c | Title only: "Fuel truckers to install GPS trackers in proposed regulations" (lead, not used in findings) | SNIPPET-ONLY |
| E-63 | https://www.liquipvictoria.com.au/liquip.com/login/datasheets/Tanker/DIP100_SALE_SENSOR_DATASHEET_DIP00106.pdf ; https://tanktransport.com/2026/10/garnet-seelevel-flair-808-bt3/ ; https://www.emerson.com/en/measurement-instrumentation/industries/oil-and-gas/level-measurement-for-tanker-trucks-and-transport-trailers ; https://www.opwglobal.com/products/us/transportation-products/tank-truck-products/electrical-tank-truck-products/autotemp/autotemp | Liquip; Tank Transport (trade press); Emerson; OPW (vendors) | n/c; 2026-10 | "level sensor (Diptronic) assemblies for measuring the compartment contents on road tankers" | SNIPPET-ONLY |

---

## 5. Access problems

1. **Total fetch block.** `WebFetch` returned `getaddrinfo ENOTFOUND` for all eight hosts tried: www.sicpa.com, www.mrsoilnigplc.net, www.opwglobal.com, leadership.ng, sweetcrudereports.com, allafrica.com, en.wikipedia.org, wialon.com. `curl` through the agent proxy returned `CONNECT tunnel failed, response 403`. The session environment ("Default") allows only www.youtube.com, youtube.com, d8j0ntlcm91z4.cloudfront.net and media.flora.ai. Fetching was stopped after the pattern was clear. **To verify this section, the environment's network settings must allow the hosts in the Sources table** (minimum set: opwglobal.com, kra.go.ke, mixtelematics.com, wialon.com, thisdaylive.com, guardian.ng, businessday.ng, nairametrics.com, kathmandupost.com, bharatpetroleum.in, eparlib.sansad.in, argusmedia.com, standardmedia.co.ke, myjoyonline.com, microlise.com, jv-technoton.com, teltonika-gps.com, mrsoilnigplc.net, sweetcrudereports.com, allafrica.com).
2. **Excerpts are second-hand.** They come from the search tool's result text, not from the pages. Some fragments were returned without a clear one-to-one URL mapping (marked). Publication dates were mostly not shown.
3. **No environment change was requested** by this worker; the decision to widen network access affects the user's default environment and is left to the orchestrator/user.
4. **Vendors expected but not sourced** (searched, no usable result, therefore omitted from the table): Scully, Alfons Haar, Sening/TechnipFMC, MechTronic, Emco Wheaton, Dover Fueling Solutions (as distinct from OPW), Escort, Streamax, Samsara/Motive/Lytx as tanker vendors, Geotab, Ctrack (one line only), Frotcom Nigeria (contact page only), Halogen, Tracker.ng, Move Monkey (proposal document only). Searches: "MechTronic OR Scully OR Emco Wheaton OR Dover Fueling tank truck electronic sealing system ..."; "sealed parcel delivery tank truck system ... Sening OR Bartec OR Alfons Haar OR MechTronic"; "Scully OR Alfons Haar OR Bartec ..."; "Cartrack Nigeria OR Fenix Telematics OR Halogen OR Tracker.ng ...".
5. **Search tool limits.** WebSearch is US-only and returned many patent PDFs for technical queries; boolean OR queries were loosened by the tool. 41 searches run, all in "standard" mode.
6. **Stale sources.** E-16, E-28, E-29, E-32, E-34, E-40, E-42, E-43, E-44, E-50, E-51 are older than 24 months or undated.
7. **Promotional weighting.** Of 60+ source rows, the majority are vendor, reseller or marketplace pages. The only regulator/primary documents are KRA notices (E-10), BPCL tender (E-30), Indian parliamentary answers (E-29), OIML/UK type approval (E-19) and MRS's own page (E-39) — none opened.
