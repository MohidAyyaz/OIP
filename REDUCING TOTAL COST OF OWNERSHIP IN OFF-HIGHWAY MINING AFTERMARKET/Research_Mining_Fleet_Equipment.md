# Mining Fleet Equipment: OEMs, Telematics, Maintenance & Economics

**Date:** 2026-03-30
**Purpose:** Reference document for FilterIQ proposal development

---

## 1. Major OEMs and Equipment Types

| OEM | HQ | Key Mining Products | Telematics System |
|-----|-----|---------------------|-------------------|
| **Caterpillar** | USA | 793/797 haul trucks, D11 dozers, 6060 shovels, 994K loaders | Product Link / VisionLink / MineStar |
| **Komatsu** | Japan | 930E/980E trucks, PC8000 shovels, WA1200 loaders, D475A dozers | KOMTRAX / My Komatsu |
| **Hitachi** | Japan | EH5000 trucks, EX8000 shovels | ConSite / Telematics API |
| **Liebherr** | Switzerland | T 284 truck, R 9800 shovel, PR 776 dozer | LiDAT |
| **Volvo CE** | Sweden | A60H ADTs, EC950F excavators | CareTrack / ActiveCare Direct |
| **John Deere** | USA | 944K loaders, 1050K dozers, ADTs | JDLink |
| **Epiroc** | Sweden | SmartROC drill rigs, underground loaders | Certiq |
| **Sandvik** | Sweden | Underground trucks/loaders, drill rigs | OptiMine / AutoMine |
| **SANY** | China | SRT95C trucks, SY980H excavators | SYMC |
| **XCMG** | China | XDE400 trucks, XE7000 excavators | XCMG-Cloud |

**Market size:** ~$70B (2025) → $97.5B by 2030 (CAGR ~6.8%). Cat, Komatsu, Sandvik lead; Chinese OEMs growing fast on price.

---

## 2. Typical Fleet Sizes

| Scale | Total Equipment | Haul Trucks | Excavators/Shovels | Support |
|-------|----------------|-------------|--------------------| --------|
| **Small** (<10 Mt/yr) | 20-50 | 5-15 | 2-4 | 10-25 |
| **Medium** (10-50 Mt/yr) | 50-150 | 15-60 | 4-10 | 30-80 |
| **Large** (50+ Mt/yr) | 150-400+ | 60-200+ | 10-20+ | 80-200+ |

**Reference:** Australia alone operates ~5,994 trucks, 1,956 dozers, 1,064 excavators, 868 graders, 747 wheel loaders.

---

## 3. OEM Telematics Systems

### Caterpillar — Product Link / VisionLink / MineStar
- Product Link hardware transmits via cellular/satellite
- VisionLink cloud portal; new APIs replace legacy AEMP 1.2 with ISO 15143-3 (AEMP 2.0)
- 3rd Party API Integrations Tool at digital.cat.com (supports Bomag, Deere, Hitachi, Volvo, Geotab)
- **Data:** Location, engine hours, fuel consumption, idle time, fault codes, utilization, payload

### Komatsu — KOMTRAX / My Komatsu
- KOMTRAX on-machine hardware; KOMTRAX Plus for enhanced data
- My Komatsu analytics hub with AEMP 2.0/ISO 15143-3 interoperability
- **Data:** Location, operating hours, fuel level/consumption, error codes, water temp, hydraulic pressure, load

### Hitachi — ConSite / Telematics API
- ConSite provides daily health reports with utilization and anomaly alerts
- Telematics API compliant with ISO 15143-3; 10-min and 60-min data frequency options
- **Data:** Location, engine hours, fuel consumption, idle ratio, error codes, operating mode

### John Deere — JDLink
- JDLink M Modem with automatic data flow, remote software updates, dealer diagnostics
- JDLink Machine Data API (AEMP 2.0) available
- **Data:** Location, engine hours, fuel used, idle time, DTCs, utilization

### Volvo CE — CareTrack / ActiveCare Direct
- CareTrack: service reminders, history, engine load, brake/differential lock usage
- ActiveCare Direct: proactive monitoring with Volvo analysts interpreting fault codes
- **Data:** Location, operating hours, fuel consumption, fault codes, service schedules

### Liebherr — LiDAT
- Fleet management covering location, operating data, fuel consumption
- Less open API ecosystem; integration typically through dealer channels

### Cross-OEM Standard: AEMP 2.0 / ISO 15143-3
- **Common JSON/XML payload** for key parameters: position, hours, fuel, machine status
- **Five primary parameters** every mixed-fleet system should ingest as minimum
- Vendor-neutral: works across Cat, Komatsu, Hitachi, Deere, Volvo, and others
- Supported by Trackunit, Teletrac, Fleetio, HCSS, etc.

---

## 4. ECU/ECM Data via J1939 CAN Bus

### Overview
J1939 is the dominant communication standard for heavy-duty off-highway ECUs over CAN bus. Uses **Parameter Group Numbers (PGN)** and **Suspect Parameter Numbers (SPN)**.

### Key Parameters Available

| Category | PGN | SPNs | Parameters |
|----------|-----|------|------------|
| **Engine** | 61444 | 190, 513, 512 | RPM, torque %, driver demand torque |
| **Temperature** | 65262 | 110, 174, 175, 176, 52 | Coolant, fuel, oil, turbo oil, intercooler temp |
| **Fluids/Pressure** | 65263 | 100, 94, 96, 111 | Oil pressure, fuel delivery pressure, fuel level, coolant level |
| **Fuel** | 65257 | 250, 182 | Total fuel used, trip fuel, instantaneous rate |
| **Air Intake** | 65270 | 106 | **Intake manifold pressure (direct air filter restriction indicator!)** |
| **Diagnostics** | DM1 | Various | Active DTCs with lamp status (SPN + FMI + occurrence count) |
| **History** | DM2 | Various | Previously active DTCs |

### Filtration-Relevant J1939 Parameters (Free Data)
- Intake manifold pressure → air filter restriction
- Fuel delivery pressure → fuel filter restriction
- Hydraulic filter DP (on equipped machines)
- Oil pressure trends → oil degradation
- Coolant temperature anomalies → coolant filter issues
- Engine load factor → contamination ingress rate correlation

---

## 5. Maintenance Schedules and Filter Intervals

| Interval | Service Actions |
|----------|----------------|
| **10 hrs (daily)** | Visual inspection of air filter indicators, check fluid levels, drain water separators |
| **250 hrs** | Engine oil + filter change, fuel water separator drain/replace, lubrication |
| **500 hrs** | Engine oil + filter (standard), primary + secondary fuel filter, transmission/final drive fluid + filters |
| **1,000 hrs** | Hydraulic oil filter, hydraulic oil change, coolant flush/replace, air filter element (inner/outer) |
| **2,000 hrs** | Major hydraulic service, transmission oil + filter, final drive oil, complete fluid analysis |
| **4,000-6,000 hrs** | Major overhaul inspections, cooling system overhaul, complete hydraulic flush |

### Filter-Specific Intervals
- **Fuel filters:** Primary every 250-500 hrs; secondary every 500 hrs
- **Engine oil filters:** Every 250-500 hrs (depending on oil analysis)
- **Air filters (outer):** Every 1,000 hrs or when restriction triggers; inner every 2,000 hrs
- **Hydraulic filters:** Return line at 1,000 hrs; high-pressure at 2,000 hrs
- **Water separators:** Drain daily; replace every 250-500 hrs

**Critical gap:** These are static OEM schedules regardless of actual condition. Equipment in extremely dusty conditions may need air filter service at 250-500 hrs vs 1,000. This is exactly what condition-based monitoring addresses.

---

## 6. Downtime Costs Per Hour

| Equipment Type | Cost/Hour | Notes |
|---------------|-----------|-------|
| **Ultra-class haul truck** (Cat 797, Komatsu 980E) | $5,000-$20,000 | Major breakdowns: up to $2M/day with cascading delays |
| **Large hydraulic excavator/shovel** | $10,000-$50,000 | Primary shovel down → all trucks stop; cascading $180K/hr |
| **Large dozer** (D11) | $2,000-$8,000 | Depends on push vs ripping duty |
| **Wheel loader** | $1,500-$5,000 | |
| **Motor grader** | $1,000-$3,000 | Road delays impact truck cycle times |
| **Drill rig** | $3,000-$10,000 | Delays blast schedule → cascading |
| **General mining truck** | $1,000+ | Minimum baseline |

**At 8hrs per service event:** Haul truck routine service = **$40,000-$160,000 lost production**.

Mining equipment runs **600+ hrs/month**. World-class mines achieve 92-94% haul truck availability, 90-92% shovel availability.

---

## 7. Common Filtration Failure Modes

### Air Filtration
- **Failure:** Filter bypass (poor seal), element rupture, restriction beyond limits
- **Consequence:** Dust ingestion → cylinder/piston ring wear, turbocharger erosion, intake valve damage. Can reduce engine life by 50-80%. Single dust event can destroy $200K-$500K+ engine

### Fuel Filtration
- **Failure:** Water contamination pass-through, media degradation, plugging
- **Consequence:** Injector erosion (30,000+ PSI common-rail), pump cavitation, fuel system corrosion. Particles as small as 4 microns cause damage

### Hydraulic Filtration
- **Failure:** Filter bypass, element collapse, media migration
- **Consequence:** **75% of all hydraulic failures caused by contaminated fluid.** Abrasion/scoring → secondary contamination chain reaction. Component replacement: $100K-$500K+

### Oil Filtration
- **Failure:** Extended intervals, bypass valve opening, media saturation
- **Consequence:** Bearing wear, camshaft/crankshaft damage. Engine rebuilds on mining trucks: $300K-$1M+

### Financial Impact
- Advanced filtration saved one operation **$1,450,000 in a single year**
- Each prevented catastrophic failure saves 200-500 hrs downtime + parts
- Contamination-induced failures = leading cause of unplanned downtime in hydraulic equipment

---

## 8. Key Insights for Solution Design

1. **J1939 CAN bus provides 50%+ of monitoring data for free** — no additional sensors needed for engine parameters
2. **AEMP 2.0/ISO 15143-3 enables vendor-neutral mixed-fleet data** without proprietary OEM agreements
3. **No existing platform monitors filter differential pressure** — OEM telematics track hours and generic fault codes, not filter condition
4. **The economics are overwhelming** — modest improvements in filter life or service timing save hundreds of thousands per machine per year
5. **Mixed fleets are the norm** — solution must be OEM-agnostic
6. **Condition-based > time-based** — static schedules don't account for actual dust, fuel quality, or load factors
