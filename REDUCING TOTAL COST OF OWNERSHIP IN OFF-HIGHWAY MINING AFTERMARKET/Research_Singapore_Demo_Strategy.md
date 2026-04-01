# Singapore Prototype Demonstration Strategy

**Date:** 2026-03-30
**Purpose:** Reference document for FilterIQ proposal development

---

## 1. Mining/Quarry Operations in Singapore

**There are no active mining or quarry operations in Singapore.** All historical quarries decommissioned:

- **Pulau Ubin quarries** (Balai, Kekek, Ketam, Pekan, Petai, Ubin) — closed by 1999, now scenic water bodies / NParks conservation
- **Bukit Timah quarries** (Hindhede, Singapore Quarry, Dairy Farm) — preserved as nature reserves
- **Mandai Quarry** — repurposed as underground ammunition facility (MOD, completed 2008)

### Closest Alternatives
- **Tuas industrial area** — heaviest industrial zone, active construction, aggregate yards, heavy equipment
- **Tuas Mega Port construction** — one of world's largest infrastructure projects, heavy earth-moving equipment in use
- **Various construction sites** — excavators, loaders, dumpers in active daily use across Singapore

---

## 2. IMDA PIXEL Innovation Hub

**Location:** One-North innovation district, 28,000 sq ft

### Relevant Facilities
- **Prototyping Lab** — building/iterating digital products
- **5G Living Lab** — one of Singapore's four 5G testbeds
- **AR/VR Lab**, Usability Testing Lab
- Co-working, meeting rooms, incubation suites

### Support for OIP Winners
- Complimentary innovation consultancies (Design Thinking, UI/UX, Digital Storytelling)
- Subsidised project-based coaching
- Network of 13,000+ technology solution providers
- Mentorship connections

### Focus Areas
AR/VR, AI, **IoT**, and 5G — IoT explicitly within scope.

### Limitation
Primarily digital/software space. No heavy workshop facilities or outdoor areas for equipment demos. Good for dashboard development, UX testing, and software prototyping.

**Contact:** pixel@imda.gov.sg

---

## 3. Heavy Equipment Rental in Singapore

| Company | Equipment | Notes |
|---------|-----------|-------|
| **EVA Rental** | 100+ excavators | Daily/weekly, +65 8870 0883 |
| **Antbuildz** | Mini to large excavators | SGD 1,000-5,000/month |
| **Koh Kock Leong** | Excavators, cranes, bulldozers, loaders | One of largest selections |
| **Huationg Global** | Full range inc. bulldozers, wheel loaders | Listed company, large fleet |
| **INA Engineering** | Wide range excavators/loaders | Short-term rentals |
| **Multi Ways Equipment** | Excavators, wheel loaders | One of largest suppliers |
| **HeavyEquipment.com.sg** | 1T mini to 50T excavators | Range of sizes |

**Practical approach:** Rent a 5-10T excavator for 1-2 weeks from Antbuildz or EVA Rental (~SGD 1,000-2,000/month) for live sensor demo.

---

## 4. IMDA IoT/Wireless Regulations

### Registration Schemes

| Scheme | Device Types | Timeline | Cost |
|--------|-------------|----------|------|
| **ESER** | Short-range devices, BLE, Wi-Fi | 1-2 weeks | Free |
| **SER** | Mobile phones, broadband modems | 2-4 weeks | Moderate |
| **GER** | Base stations, IoT equipment | 4-6 weeks | Higher |

### Key Frequency Allocations
- **LoRa/LoRaWAN:** 920-925 MHz, max 500mW ERP. IMDA TS SRD specification.
- **BLE:** 2.4 GHz, covered under ESER — fast and free registration
- **Wi-Fi:** 2.4/5 GHz, ESER
- **RFID (923-925 MHz):** Up to 2W ERP with IMDA licensing

### For Prototype
- BLE modules with CE/FCC certification → ESER (free, 1-2 weeks)
- LoRa at 920-925 MHz → comply with IMDA TS SRD
- **Use pre-certified modules** (e.g., Semtech SX1262-based with existing IMDA registration) to avoid custom type approval
- IMDA strongly accepts CE (RED) test reports — European-certified modules have straightforward path

---

## 5. Previous OIP Winners & Success Patterns

### Notable Winners
- **Vouch** — Won 4 OIP challenges. Intelligent digital concierge, 50%+ Singapore hotels, 90% automation. Success: repeated wins, clear ROI
- **SourceSage** (with Visa) — Smart digital invoicing/payment. Success: clear pain point, measurable efficiency
- **Tagvance** (with MPA) — Buoy management IoT solution. Success: practical IoT for specific operational need
- **Stemly** (with WingArc1st) — Decision-intelligence for supply chain. Success: data-driven, aligned with challenge owner's core business
- **SafeEvent** — Facial recognition + wearable tracking. Success: **live demo at real event**
- **Circular Unite** — AI waste-to-resource marketplace. Success: sustainability + new revenue streams

### Common Success Patterns
1. **Clear, measurable operational impact** (reduced man-hours, automation rates, cost savings)
2. **Live demonstration in real or realistic setting**
3. **Alignment with challenge owner's business model expansion**
4. **Scalability beyond initial use case**
5. **Quick path to deployment** — works out of the box
6. **Building ongoing relationships** — winners return for multiple challenges

---

## 6. Typical OIP Timeline

| Phase | Duration | Estimated Dates |
|-------|----------|----------------|
| Submission period | ~3 weeks | Now through **17 Apr 2026** |
| Stage 1 evaluation | 4-8 weeks | May-June 2026 |
| Stage 2 evaluation (shortlisted) | June-August 2026 |
| Demo Day / finalist selection | August-September 2026 | May be held overseas |
| Prototype development (after selection) | 3-6 months | ~Sep 2026 to Feb 2027 |
| Final prototype delivery | — | ~Q1 2027 |

**Payment:** Typically 30% upfront on selection, remainder on successful prototype completion. Total: up to EUR 30,000.

---

## 7. Hardware Prototyping Resources in Singapore

### Makerspaces & Fab Labs

| Facility | Location | Key Equipment |
|----------|----------|--------------|
| **OneMaker Group** | 30 Kallang Place #04-01/02 | 3D printers, CNC, laser cutting |
| **Makerspace@NDC** | National Design Centre, 111 Middle Rd | 3D printing, CNC, workshops |
| **FabLab SP** | Singapore Polytechnic | 3D printers, laser cutters, **PCB mills**, electronic workbenches |
| **Digital Fabrication Space** | Science Centre | Digital fabrication tools |
| **IMDA PIXEL** | One-North | Digital prototyping (software/UX focus) |

### PCB Fabrication
- **Promax PCB** — Singapore-based, prototype through mass production
- **PCBWay, JLCPCB** — ship to Singapore in 3-5 days

### Electronics Components
- **RS Components Singapore**, **Element14** — next-day delivery for sensors, MCUs, dev boards
- **Sim Lim Tower** — local electronics market

---

## 8. Demo Strategy: Simulated vs Real

### IMDA's Framework
- **POC stage:** "Demonstration of technical viability in a lab setting" — lab acceptable
- **Prototype stage:** "Working prototype tested in an **intended or simulated environment**" — simulated explicitly acceptable

### Challenge Brief
> "The prototype must be demonstrated in Singapore."

Does NOT require demonstration on active mining site or operating equipment.

### Recommended Hybrid Demo Approach

**Real Hardware (1-2 vehicles):**
1. Rent mini excavator from Antbuildz/EVA Rental (~SGD 2K)
2. Install sensors on real machine — judges watch live 30-minute installation
3. Gateway reads live J1939 CAN bus data
4. BLE sensor data flows through LoRaWAN to cloud
5. Mobile app shows real-time dashboard

**Simulated Fleet (48 vehicles):**
1. Python simulator generates realistic data for 50-vehicle mixed fleet (Cat 793F, Komatsu PC4000, Liebherr R9800)
2. Progressive filter clogging curves, vibration degradation, maintenance events, seasonal variation
3. Same AWS IoT Core pipeline as real sensors
4. Dashboard shows full 50-vehicle fleet (2 real + 48 simulated)

**Demo Venues:**
- Equipment rental yard (e.g., Koh Kock Leong, Huationg) as "field site"
- PIXEL for dashboard/software demo + design consultancy
- Outdoor industrial area in Tuas for realistic setting

### Key Demo Moments
1. "Watch me install this in 30 minutes with no tools" (live)
2. "Two vehicles are real, 48 are simulated at mine-site scale"
3. "This truck's filter predicted to fail in 3 days — tap here to order M+H replacement"
4. "Offline mode: Wi-Fi off, app still works, syncs on reconnect"
5. "TCO dashboard: condition-based replacement saves 23%"

### Why This Works
Previous OIP winners succeeded by showing practical, working solutions in realistic (not production) settings. MANN+HUMMEL and IMDA clearly expect a Singapore-based demo proving the technology — not a mine deployment. Convincing demo on real equipment in a yard + polished fleet dashboard fully satisfies the requirement.

---

## 9. Prototype Budget Estimate

| Category | Item | Cost (EUR) |
|----------|------|-----------|
| **Hardware** | 2x vehicle gateways (InHand VT320 or similar) | 650 |
| | 10x BLE sensor kits (RAK WisBlock) | 750 |
| | 1x LoRaWAN gateway (RAK WisGate) | 130 |
| | 1x Raspberry Pi 5 (edge server) | 75 |
| | Enclosures, cables, connectors, mounting | 470 |
| | Dev boards, tools, misc electronics | 470 |
| **Hardware subtotal** | | **~2,545** |
| **Equipment** | Excavator/loader rental (1-2 weeks) | 2,800 |
| **Cloud** | AWS (3 months dev + demo) | 470 |
| **Software Dev** | Gateway firmware, cloud setup, mobile app, simulator, ML model | 12,000 |
| **Demo Logistics** | Venue, travel, shipping, contingency | 7,185 |
| **Contingency** | | 5,000 |
| **TOTAL** | | **~30,000** |
