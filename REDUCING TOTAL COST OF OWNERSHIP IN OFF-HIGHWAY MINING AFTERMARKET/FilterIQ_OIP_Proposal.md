# FilterIQ: OIP Submission Proposal

## Reducing Total Cost of Ownership in Off-Highway Mining Aftermarket

**Challenge:** MANN+HUMMEL — MH Innovates 2026 / IMDA OIP Call 28
**Submission Deadline:** 17 April 2026, 1600 hours (SGT/GMT+8)
**Platform:** https://www.openinnovation.sg/challenges

---

## 1. SOLUTION PROPOSAL

### 1.1 Problem Summary

Mining operators managing off-highway fleets face four compounding challenges:

1. **$40,000–$160,000 lost per routine service event** — 8 hours average downtime at $5,000–$20,000/hour for haul trucks alone
2. **Static OEM maintenance schedules** ignore actual equipment condition — filters replaced too early (wasted spend) or too late (catastrophic failure costing $200K–$1M+)
3. **Fragmented fleet visibility** — typical mine runs 3–6 OEM brands with 10+ separate telematics portals, none monitoring filtration condition
4. **Manual aftermarket engagement** — no digital tools for proactive parts ordering, inventory optimization, or customer insights

No existing platform combines cross-OEM filtration monitoring, predictive maintenance, and integrated aftermarket parts intelligence.

### 1.2 Solution Overview: FilterIQ

**FilterIQ** is an integrated telematics and predictive maintenance platform that enables mining operators to shift from time-based to condition-based maintenance — reducing unplanned downtime, extending filter life, and driving MANN+HUMMEL aftermarket revenue through integrated parts ordering.

#### How It Works

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│  5 BLE Sensor│     │   Vehicle    │     │    Cloud     │     │  Mobile App  │
│  Nodes/Vehicle│────▶│   Gateway    │────▶│  Analytics   │────▶│  Dashboard   │
│  ($195 total) │     │  + J1939 CAN │     │  + ML Engine │     │  + Ordering  │
│              │     │  ($85)       │     │             │     │             │
│ DP, vibration│     │ Engine data  │     │ Predict     │     │ Alert ──▶   │
│ temp, turbid.│     │ for FREE     │     │ filter life │     │ Order part  │
│ No SIM cards │     │ Edge ML      │     │ Fleet optim.│     │ in 2 taps   │
└──────────────┘     └──────────────┘     └──────────────┘     └──────────────┘
     BLE 5.x              LoRaWAN              AWS IoT            Capacitor
   (zero cost)          (zero SIM)           (~$400/mo)         (offline-first)
```

#### Four Pillars

**Pillar 1: Plug-and-Play Hardware**
- 5 sensor nodes per vehicle monitoring air, hydraulic, fuel, coolant filters + engine vibration
- BLE 5.x communication to a single vehicle gateway — **no per-sensor SIM cards** (saves $9,000+/year for 50 vehicles vs NB-IoT)
- Gateway taps J1939 CAN bus for free engine data (RPM, oil pressure, coolant temp, intake restriction, fault codes)
- 30-minute installation per vehicle with magnetic/clamp mounts, QR code provisioning, zero configuration

**Pillar 2: Predictive Intelligence**
- Three-tier ML architecture: TinyML on sensors (anomaly detection, <5ms), TFLite on gateway (filter life prediction, ~150ms), SageMaker in cloud (fleet optimization)
- Predicts remaining useful life for each filter type based on actual differential pressure trends, engine load, operating conditions
- Replaces static 250/500/1,000-hour OEM schedules with condition-based thresholds
- Vibration and acoustic analysis for early engine/drivetrain anomaly detection

**Pillar 3: Unified Fleet Management**
- OEM-agnostic via J1939 (universal across Cat, Komatsu, Hitachi, Liebherr, Volvo, Deere) + AEMP 2.0 API
- Single dashboard for mixed-brand fleets across multiple sites
- Fleet-wide maintenance schedule optimization — coordinate filter changes to minimize total downtime windows
- Real-time GPS tracking, fault code monitoring, and equipment utilization analytics

**Pillar 4: Integrated Aftermarket Commerce**
- Alert triggers M+H part suggestion via cross-reference database (the competitive moat)
- One-tap ordering directly from alert notification
- Inventory management with automated reorder points
- TCO analytics showing filter spend, downtime cost, and savings from condition-based maintenance
- LS&E cross-sell: recommend MANN+HUMMEL water and air filtration solutions for site-wide environmental compliance

### 1.3 Addressing the Challenge Requirements

| Challenge Requirement | FilterIQ Response |
|----------------------|-------------------|
| **Integrated Telematics & Predictive Maintenance** | |
| Remote monitoring via multi-purpose sensors | 5 BLE sensor nodes per vehicle: DP, vibration, acoustic, temperature, turbidity |
| Engine performance metrics beyond filtration | J1939 CAN bus: RPM, torque, oil pressure, coolant temp, fuel rate, DTCs — at zero additional cost |
| Pressure sensors before/after filter replacement | Differential pressure sensors on air, hydraulic, and fuel filter nodes |
| Vibration and sound sensors for equipment health | ADXL355 3-axis accelerometer + SPH0641LU ultrasonic MEMS microphone on engine node |
| Reliable condition monitoring anticipating failures | Three-tier ML: on-sensor anomaly flags → gateway filter life prediction → cloud fleet optimization |
| **Intelligent Maintenance Dashboard** | |
| Track remaining lifespan for filters/components | ML-predicted remaining hours per filter type, displayed as % life + countdown |
| Alerts based on actual condition, not static schedules | Threshold alerts (Monitor tier) + ML predictive alerts (Predict/Enterprise tier) |
| ECU/ECN fault code integration | J1939 DM1/DM2 diagnostic trouble codes decoded and displayed with M+H part suggestions |
| Fleet-level aggregation and scheduling | Multi-site fleet overview, consolidated maintenance calendar, parts management |
| **Smart Digital Integration** | |
| Interoperability across systems | AEMP 2.0/ISO 15143-3 for OEM telematics; REST API for ERP integration; MQTT for IoT |
| Automatic alerts for parts servicing | Push notifications, SMS, email with escalation path (info → warning → critical → fault) |
| **Mobile-First Accessibility** | |
| Phone and tablet access | Capacitor app (iOS + Android) + PWA for any browser |
| Offline data input for remote operations | RxDB/SQLite local storage, full functionality offline, auto-sync on reconnect |
| **Optimised Filter Management** | |
| Filter lifecycle tracking | Per-filter hours, DP trend history, replacement log, predicted next change |
| Predictive replacement | ML model: DP rate-of-change + engine load + ambient conditions → remaining hours |
| Inventory optimization | Current stock tracking, reorder points, auto-reorder triggers (Enterprise tier) |
| Sustainable practices (recycling) | Filter lifecycle data enables recycling tracking and sustainability reporting |
| M+H ecosystem integration | Cross-reference database, one-tap ordering, reduce competitor switching |
| **LS&E Integration** | |
| Cross-platform aftermarket + LS&E | Enterprise tier bridges vehicle filtration with site water/air monitoring |
| Environmental compliance | Regulatory alerts, filtration standards tracking, compliance reporting |
| Recommend M+H water and air solutions | Cross-sell engine based on site environmental data |
| **Performance Requirements** | |
| User-friendly in harsh environments | Large touch targets (glove-compatible), high-contrast, 3-tap-max to any action |
| Cloud-based secure storage | AWS (Timestream, DynamoDB, S3) with AES-256, TLS 1.3, X.509 device auth |
| Cost-effective, low barrier to entry | No per-sensor SIM; $399/vehicle or $15/mo HaaS; 30-min install, no specialist |

### 1.4 Subscription-Based Business Model

FilterIQ introduces three subscription tiers creating sustainable recurring revenue:

| | MONITOR | PREDICT | ENTERPRISE |
|---|---------|---------|------------|
| **Price** | **$25/veh/mo** | **$45/veh/mo** | **$75/veh/mo** |
| Real-time dashboard + alerts | Yes | Yes | Yes |
| J1939 engine data + GPS | Yes | Yes | Yes |
| Offline mobile app | Yes | Yes | Yes |
| ML predictive filter life | — | Yes | Yes |
| Work orders + parts ordering | — | Yes | Yes |
| TCO analytics | — | Yes | Yes |
| Fleet-wide optimization | — | — | Yes |
| Inventory auto-reorder | — | — | Yes |
| LS&E integration | — | — | Yes |
| Data retention | 30 days | 1 year | 5 years |

**Hardware:** $399/vehicle (buy) or $15/veh/mo Hardware-as-a-Service (24-month commitment). Starter kit: $1,999 (5 vehicles + 1 LoRa gateway).

### 1.5 Value Proposition

**For Mining Operators:**
- Reduce unplanned downtime by 30–70% through predictive maintenance
- Extend filter life by 15–25% by replacing based on condition rather than schedule
- Reduce maintenance labor by coordinating fleet-wide service windows
- Single dashboard for mixed-OEM fleets (eliminate 10+ separate portals)
- Estimated savings: $920,000–$3,000,000/year per large site

**For MANN+HUMMEL:**
- New recurring subscription revenue stream ($27K–$180K/year per site)
- 15–25% uplift in per-account filter spend through integrated ordering and reduced competitor switching
- Digital customer engagement replacing manual account management
- LS&E cross-sell channel (water membranes, air filtration for mining sites)
- Data moat: fleet-wide filtration usage data informs product development and pricing

### 1.6 Metrics of Success

| Metric | Measurement Method | Target |
|--------|-------------------|--------|
| Reduction of failure instances | Compare unplanned downtime events pre/post deployment | 30–70% reduction |
| Extended filter/parts usage | Average hours between replacements vs OEM baseline | 15–25% extension |
| Increased production time | Equipment availability % improvement | 3–5% increase (worth millions at scale) |
| Reduced maintenance planning effort | Time spent on scheduling/coordination per site | 50% reduction |
| M+H sales uplift | Per-account filter revenue pre/post platform adoption | 15–25% increase |
| New customer acquisition | Accounts onboarded through FilterIQ platform | Track quarterly |

---

## 2. COMPANY BUSINESS PROFILE

> **[TO BE COMPLETED BY SUBMITTING ORGANIZATION]**

### 2.1 Company Overview

| Field | Details |
|-------|---------|
| Company Name | [Your company name] |
| Registration Number | [Business registration / UEN] |
| Year Established | [Year] |
| Headquarters | [City, Country] |
| Number of Employees | [Number] |
| Annual Revenue | [Range or figure] |
| Website | [URL] |

### 2.2 Company Description

[Brief description of your company, core capabilities, and market positioning. 2–3 paragraphs covering:
- What the company does and its area of expertise
- Key technology capabilities relevant to this challenge (IoT, embedded systems, cloud platforms, mobile development, ML/AI)
- Geographic presence and operational capacity]

### 2.3 Relevant Track Record

| Project | Client/Industry | Year | Relevance |
|---------|----------------|------|-----------|
| [Project name] | [Client/sector] | [Year] | [How it relates to this challenge] |
| [Project name] | [Client/sector] | [Year] | [How it relates to this challenge] |
| [Project name] | [Client/sector] | [Year] | [How it relates to this challenge] |

### 2.4 Technical Capabilities

| Capability | Evidence |
|-----------|----------|
| IoT / Embedded Systems | [Experience with BLE, LoRa, CAN bus, sensor integration] |
| Cloud / Data Platforms | [AWS/Azure IoT, time-series databases, API development] |
| Mobile Development | [React Native/Capacitor, offline-first apps, field deployment] |
| Machine Learning | [Predictive maintenance models, TinyML, edge inference] |
| Industrial / Mining Domain | [Prior work in heavy industry, mining, or fleet management] |
| Hardware Prototyping | [PCB design, enclosure design, sensor calibration] |

### 2.5 Certifications and Standards

[List any relevant certifications: ISO 27001, ISO 9001, AWS Partner, etc.]

---

## 3. TEAM PROFILE

> **[TO BE COMPLETED BY SUBMITTING ORGANIZATION]**

### Core Team Members

#### Project Lead
| Field | Details |
|-------|---------|
| Name | [Name] |
| Role | Project Lead / Solution Architect |
| Experience | [Years] years in [relevant field] |
| Relevant Background | [Key qualifications, prior projects] |
| Certifications | [AWS Solutions Architect, PMP, etc.] |

#### Embedded Systems / IoT Engineer
| Field | Details |
|-------|---------|
| Name | [Name] |
| Role | Hardware & Firmware Lead |
| Experience | [Years] years in embedded systems |
| Relevant Background | [BLE, LoRa, CAN bus, sensor integration experience] |
| Certifications | [Relevant certifications] |

#### Cloud / Backend Engineer
| Field | Details |
|-------|---------|
| Name | [Name] |
| Role | Cloud Architecture & Backend |
| Experience | [Years] years in cloud/IoT platforms |
| Relevant Background | [AWS IoT, time-series DB, API development] |
| Certifications | [AWS Certified, etc.] |

#### Mobile / Frontend Developer
| Field | Details |
|-------|---------|
| Name | [Name] |
| Role | Mobile App & Dashboard |
| Experience | [Years] years in mobile development |
| Relevant Background | [React, Capacitor, offline-first, industrial UX] |
| Certifications | [Relevant certifications] |

#### Data Scientist / ML Engineer
| Field | Details |
|-------|---------|
| Name | [Name] |
| Role | Predictive Maintenance Models |
| Experience | [Years] years in ML/AI |
| Relevant Background | [Predictive maintenance, TinyML, edge inference, industrial data] |
| Certifications | [Relevant certifications] |

#### Industrial Domain Advisor (Optional)
| Field | Details |
|-------|---------|
| Name | [Name] |
| Role | Mining / Heavy Equipment Advisor |
| Experience | [Years] years in mining/heavy industry |
| Relevant Background | [Fleet management, maintenance operations, filtration] |

---

## 4. PROTOTYPE DEVELOPMENT TIMELINE

### 4.1 Overview

The prototype will demonstrate end-to-end functionality: physical sensors on real equipment, LoRaWAN backhaul, cloud analytics, and a mobile dashboard with predictive maintenance and parts ordering — supplemented by simulated fleet-scale data.

**Prototype demonstrated in Singapore** using rented heavy equipment + IMDA PIXEL facilities.

### 4.2 Phase Breakdown

#### Phase 1: Foundation (Weeks 1–4)

| Week | Milestone | Deliverables |
|------|-----------|-------------|
| 1 | Project kickoff, detailed design review with M+H | Architecture sign-off, data model, API contracts |
| 1–2 | Hardware procurement | Gateway dev boards (ESP32-S3 + CAN + LoRa), RAK WisBlock sensor kits, LoRaWAN gateway, Raspberry Pi 5 |
| 2–3 | Gateway firmware v1 | BLE scanner, J1939 CAN decoder (10 core PGNs), LoRaWAN uplink, microSD logging |
| 3–4 | Cloud infrastructure | AWS IoT Core, Timestream, Lambda pipelines, DynamoDB schema, Cognito auth, API Gateway |

#### Phase 2: Core Platform (Weeks 5–10)

| Week | Milestone | Deliverables |
|------|-----------|-------------|
| 5–6 | Sensor node firmware | nRF52840 BLE advertising, sensor reading, TinyML anomaly detection |
| 5–7 | Mobile app v1 | Fleet overview, vehicle detail, sensor readings, offline storage (RxDB), QR provisioning wizard |
| 7–8 | ML model training | Filter RUL prediction model (XGBoost → TFLite), trained on synthetic data from M+H filter curves |
| 8–9 | Edge ML integration | TFLite on gateway, filter life predictions in data payload |
| 9–10 | Alert system | Push notifications, alert escalation, work order creation |

#### Phase 3: Differentiation (Weeks 11–16)

| Week | Milestone | Deliverables |
|------|-----------|-------------|
| 11–12 | M+H parts integration | Filter catalog + cross-reference database, one-tap ordering flow |
| 12–13 | TCO dashboard | Cost per hour, cost per ton, filter spend analytics, savings projections |
| 13–14 | Fleet simulator | Python service generating realistic 50-vehicle mixed-fleet data through same pipeline |
| 14–15 | Sensor enclosures | IP67 enclosures for sensor nodes and gateway (3D printed prototypes → production samples) |
| 15–16 | Integration testing | End-to-end testing, security hardening, performance optimization |

#### Phase 4: Demo Preparation (Weeks 17–20)

| Week | Milestone | Deliverables |
|------|-----------|-------------|
| 17 | Equipment rental | Secure 1–2 pieces of heavy equipment in Singapore (excavator/loader) |
| 17–18 | Field installation | Mount sensors + gateway on real equipment, validate J1939 data flow |
| 18–19 | Demo scripting | Rehearse installation demo, dashboard walkthrough, predictive alert scenario |
| 19–20 | Demo Day preparation | Final polish, backup hardware, presentation materials |

### 4.3 Milestone Summary

```
Week  1────4────8────12────16────20
      │    │    │     │     │     │
      ▼    ▼    ▼     ▼     ▼     ▼
   Kickoff  GW   ML   Parts  Int.  DEMO
   & Cloud  +App Model  +TCO  Test  DAY
   Setup    v1   Live   Done  Done
```

### 4.4 Risk Mitigation

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| J1939 CAN bus variation across OEMs | Medium | Medium | Focus on 10 universal PGNs (61444, 65262, 65263, 65270, 65257, DM1/DM2); test with multiple OEM diagnostic simulators |
| Sensor accuracy in harsh vibration | Medium | Low | Use industrial-rated MEMS sensors (ADXL355); validate with controlled vibration testing |
| LoRa range insufficient at demo site | Low | Medium | LTE Cat-M1 fallback on gateway; pre-survey demo location |
| ML model accuracy with limited real data | High | Medium | Train on synthetic data from M+H filter performance curves; calibrate during field testing; clearly communicate model improves with deployment data |
| Equipment rental availability | Low | High | Book 4+ weeks in advance; identify 3 backup rental companies |
| AWS cost overrun during development | Low | Low | Use free-tier where possible; set billing alerts; estimated $470 for 3 months |

---

## 5. SCALABILITY CONSIDERATIONS

### 5.1 Technical Scalability

| Dimension | Prototype | Pilot | Production | Enterprise |
|-----------|-----------|-------|------------|------------|
| **Vehicles** | 2 real + 48 simulated | 20–50 | 200–500 | 1,000+ |
| **Sites** | 1 (Singapore demo) | 2–3 | 10–50 | 100+ globally |
| **Sensors/vehicle** | 5 | 5 | 5–10 | 5–10 + custom |
| **Data ingestion** | ~12 MB/day | ~120 MB/day | ~1.2 GB/day | ~12 GB/day |
| **Cloud cost** | ~$100/mo | ~$400/mo | ~$2,000/mo | ~$10,000/mo |

**Architecture scales linearly:** AWS IoT Core handles millions of devices. LoRaWAN gateways support thousands of nodes each. DynamoDB and Timestream auto-scale with zero provisioning.

### 5.2 Geographic Scalability

| Region | LoRa Frequency | Regulatory | Market Opportunity |
|--------|---------------|------------|-------------------|
| **Singapore/SEA** | AS923 (920-925 MHz) | IMDA ESER/SRD | Prototype + first pilots |
| **Australia** | AU915 (915-928 MHz) | ACMA compliant | Largest mining equipment fleet globally |
| **Americas** | US915 (902-928 MHz) | FCC Part 15 | Largest mining market by value |
| **Europe** | EU868 (863-870 MHz) | CE RED | Strong regulatory environment |
| **Africa** | EU868 or AS923 (varies) | Country-specific | Rapidly growing mining sector |

Gateway firmware auto-selects frequency plan based on GPS location. No hardware changes needed for global deployment.

### 5.3 Equipment Scalability

J1939 CAN bus is universal across all major off-highway OEMs:
- **Caterpillar, Komatsu, Hitachi, Liebherr, Volvo CE, John Deere, Epiroc, Sandvik, SANY, XCMG**
- Same gateway firmware, same sensor nodes, same dashboard
- Equipment-specific mounting guides provided per model (photos + diagrams)

Beyond mining, the same platform addresses:
- **Construction** — excavators, loaders, dozers, cranes
- **Quarrying** — crushers, conveyors, haul trucks
- **Agriculture** — tractors, harvesters, sprayers
- **Power generation** — gensets, compressors
- **Marine** — vessel engines, hydraulic systems

### 5.4 Business Model Scalability

#### Revenue Growth Path

| Phase | Timeline | Revenue Model | Estimated ARR |
|-------|----------|--------------|---------------|
| **Prototype** | Month 0–6 | Prize money (EUR 30K) | — |
| **Pilot** | Month 6–12 | 3 sites × 30 vehicles × PREDICT ($45) | $48,600 |
| **Growth** | Year 2 | 20 sites × 50 vehicles × PREDICT | $540,000 |
| **Scale** | Year 3 | 100 sites × 80 vehicles × mixed tiers | $3,600,000 |
| **Mature** | Year 5 | 500 sites × 100 vehicles × mixed tiers | $22,500,000 |

#### Revenue Streams

| Stream | Description | Margin |
|--------|------------|--------|
| **Subscription** | Monthly per-vehicle SaaS fee | ~80% gross |
| **Hardware** | Sensor kits + gateways (at cost or HaaS markup) | ~30% or recurring |
| **Parts uplift** | Increased M+H filter sales through integrated ordering | M+H existing margin |
| **Professional services** | Custom ML models, ERP integration, site surveys | ~60% gross |
| **Data insights** | Aggregated fleet analytics for M+H product development | Strategic value |

#### Unit Economics (Per Vehicle, PREDICT Tier)

| Item | Monthly |
|------|---------|
| Subscription revenue | $45.00 |
| Hardware-as-a-Service revenue | $15.00 |
| **Total revenue** | **$60.00** |
| Cloud cost | ($0.67) |
| Support allocation | ($3.00) |
| Platform maintenance | ($2.00) |
| **Gross profit** | **$54.33 (91%)** |

### 5.5 Ongoing Support and Maintenance

| Activity | Frequency | Description |
|----------|-----------|-------------|
| Sensor battery replacement | Every 2–3 years | Self-service, no tools needed, battery pack swap |
| Firmware updates | Quarterly | OTA via BLE (sensors) and LoRa/LTE (gateway) |
| ML model retraining | Monthly | Automated pipeline in SageMaker, deployed to gateways |
| Platform updates | Bi-weekly | Mobile app + web dashboard feature releases |
| Security patches | As needed | Automated vulnerability scanning, expedited patching |
| Hardware warranty | 2 years | Full replacement for manufacturing defects |

### 5.6 Estimated Costs for Future Deployment

| Item | Per Site (50 vehicles) | Per Vehicle |
|------|----------------------|-------------|
| Hardware (sensors + gateways) | $19,950 | $399 |
| Site infrastructure (LoRa + edge) | $3,500 | $70 |
| Installation labor (2 technicians, 4 days) | $4,000 | $80 |
| Cloud (annual) | $4,800 | $96 |
| **Total first-year deployment** | **$32,250** | **$645** |
| **Annual recurring (subscription + cloud)** | **$31,800** | **$636** |

Compared to existing fleet management systems ($150K–$880K/year), FilterIQ delivers superior filtration-specific insights at **5–20x lower cost**.

---

## 6. EVALUATION CRITERIA ALIGNMENT

### Desirability (20%)
- Directly addresses all four pain points in the problem statement: downtime, reactive maintenance, fragmented oversight, manual engagement
- Validated by extreme downtime economics ($40K–$160K per service event)
- Use case scenario (James + Natalie) fully supported: unified dashboard, inventory visibility, technician assignment, maintenance coordination

### Scalability (20%)
- OEM-agnostic (J1939 universal), geography-agnostic (LoRa multi-frequency), equipment-agnostic
- Serverless cloud architecture scales from 5 to 100,000+ vehicles with zero re-architecture
- Extends beyond mining to construction, quarrying, agriculture, power generation

### Profitability (20%)
- 91% gross margin at unit level on PREDICT tier
- Three revenue streams: subscription + hardware + parts uplift
- ROI for customers in 3–6 months; for M+H platform in year 2
- $22.5M ARR potential at 500 sites by year 5

### Unfair Advantage (20%)
- M+H filter cross-reference database — no telematics company can replicate this filtration domain expertise
- LS&E cross-sell (water + air) — unique to M+H, no competitor can offer
- Zero per-sensor SIM cost — 10x cheaper connectivity than Donaldson Filter Minder
- 30-minute plug-and-play install — lowest deployment friction in the market

### Market Size (20%)
- Connected Mining: $17.3B (2024) → $31B (2030)
- Mining Filtration: $3.5B (2024) → $5.8B (2033)
- Mining Software/Telematics: $21.5B (2026) → $45B (2035)
- 61% of mining companies already use predictive maintenance tools — market is ready
- US$50B total market opportunity (per M+H's own assessment)

---

## 7. APPENDICES

### Appendix A: Technology Stack Summary

| Layer | Technology | License |
|-------|-----------|---------|
| Sensor MCU | Nordic nRF52840 | Commercial |
| Gateway MCU | Espressif ESP32-S3 | Commercial |
| LoRa | Semtech SX1262 | Commercial |
| CAN bus | MCP2562FD | Commercial |
| LoRaWAN Server | ChirpStack v4 | MIT (open source) |
| Edge Runtime | AWS Greengrass v2 | AWS license |
| Cloud IoT | AWS IoT Core | Pay-per-use |
| Time-series DB | AWS Timestream | Pay-per-use |
| NoSQL DB | AWS DynamoDB | Pay-per-use |
| Auth | AWS Cognito | Pay-per-use |
| ML Training | AWS SageMaker | Pay-per-use |
| Edge ML | TensorFlow Lite Micro | Apache 2.0 (open source) |
| Mobile Framework | Capacitor + React | MIT (open source) |
| Offline DB | RxDB + SQLite | Apache 2.0 |
| Visualization | Grafana OSS | AGPLv3 (open source) |

### Appendix B: Data Privacy and Security

- All sensor data encrypted in transit (TLS 1.3) and at rest (AES-256)
- Device authentication via X.509 certificates (factory provisioned)
- Role-based access control (Fleet Manager, Technician, M+H Support, Admin)
- Data sovereignty: deployable in any AWS region per customer preference
- GDPR/PDPA compliant data handling with right-to-deletion support
- No personally identifiable information collected by sensors
- Compliance roadmap: IEC 62443 (industrial security), SOC 2 Type II

### Appendix C: References and Market Data Sources

- Connected Mining Market Report (Grand View Research, 2024)
- Smart Mining Market (Mordor Intelligence, 2026)
- Mining Equipment Global Industry Report 2024–2030 (GlobeNewsWire)
- Donaldson Filter Minder Connect product documentation
- Caterpillar MineStar / VisionLink API documentation
- Komatsu KOMTRAX / AEMP 2.0 interoperability documentation
- SAE J1939 Digital Annex (PGN/SPN specifications)
- IMDA TS SRD (Short Range Device) specification for Singapore LoRa compliance
- IMDA OIP FAQ and prototype evaluation framework

---

*Document prepared for submission to IMDA Open Innovation Platform*
*Challenge: MANN+HUMMEL — Reducing Total Cost of Ownership in Off-Highway Mining Aftermarket*
*Call 28, March 2026*
