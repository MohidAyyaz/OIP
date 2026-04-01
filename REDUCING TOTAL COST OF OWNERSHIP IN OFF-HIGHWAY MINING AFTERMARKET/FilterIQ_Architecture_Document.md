# FilterIQ: Integrated Telematics Platform for Off-Highway Mining Fleet Management

## Solution Architecture Document

**Version:** 1.0
**Date:** 2026-03-30
**Challenge:** MANN+HUMMEL — Reducing Total Cost of Ownership in Off-Highway Mining Aftermarket
**Platform:** MH Innovates 2026 / IMDA Open Innovation Platform (Call 28)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Architecture Overview](#2-system-architecture-overview)
3. [Layer 0: Sensor Nodes](#3-layer-0-sensor-nodes)
4. [Layer 1: Vehicle Gateway](#4-layer-1-vehicle-gateway)
5. [Layer 2: Site Infrastructure](#5-layer-2-site-infrastructure)
6. [Layer 3: Cloud Platform](#6-layer-3-cloud-platform)
7. [Layer 4: Application Layer](#7-layer-4-application-layer)
8. [Data Flow Architecture](#8-data-flow-architecture)
9. [Predictive Maintenance Engine](#9-predictive-maintenance-engine)
10. [Deployment Approach](#10-deployment-approach)
11. [Subscription Model](#11-subscription-model)
12. [Security Architecture](#12-security-architecture)
13. [Scalability Considerations](#13-scalability-considerations)
14. [Key Differentiators](#14-key-differentiators)

---

## 1. Executive Summary

**FilterIQ** is an integrated telematics and predictive maintenance platform purpose-built for off-highway mining fleet management. It combines low-cost BLE sensor nodes, a CAN bus-integrated vehicle gateway, and a cloud-based analytics platform to deliver condition-based maintenance, predictive filter life estimation, and integrated MANN+HUMMEL parts ordering — all deployable in 30 minutes per vehicle with zero specialist skills.

### Problem
Mining operators lose $40,000–$160,000 per routine service event (8 hours downtime at $5,000–$20,000/hr) because maintenance is driven by static OEM schedules rather than actual equipment condition. No existing platform combines cross-OEM filtration monitoring with predictive maintenance and aftermarket parts intelligence.

### Solution
FilterIQ replaces time-based maintenance with condition-based maintenance by:
- Monitoring filter differential pressure, vibration, temperature, and fluid contamination in real-time
- Leveraging J1939 CAN bus data already available on every mining vehicle (engine hours, oil pressure, DTCs) at zero additional sensor cost
- Running edge ML models to predict remaining filter life and detect anomalies
- Providing a mobile-first, offline-capable dashboard with one-tap MANN+HUMMEL parts ordering
- Enabling fleet-wide maintenance coordination across mixed-OEM fleets

### Key Numbers
- **Per-vehicle hardware cost:** ~$400 (5 sensors + gateway)
- **Per-vehicle install time:** 30 minutes, no special tools
- **Recurring cost per sensor:** $0 (BLE, no SIM cards)
- **Site infrastructure:** $2,500–5,000 one-time
- **Cloud cost:** ~$400/month for 50-vehicle fleet
- **Estimated customer ROI:** 3–6 months

---

## 2. System Architecture Overview

```
╔═══════════════════════════════════════════════════════════════════════╗
║                    FILTERIQ SYSTEM ARCHITECTURE                      ║
╠═══════════════════════════════════════════════════════════════════════╣
║                                                                       ║
║  LAYER 0: SENSOR NODES (per vehicle)                                 ║
║  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐            ║
║  │Air Fltr│ │Hyd Fltr│ │Engine  │ │Coolant │ │Fuel Fltr│            ║
║  │  DP    │ │DP+Turb │ │Vib+Mic │ │Temp+Trb│ │  DP    │            ║
║  │ $35    │ │ $45    │ │ $50    │ │ $30    │ │ $35    │            ║
║  └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘ └───┬────┘            ║
║      └──────────┴──────────┴──────────┴──────────┘                  ║
║                          BLE 5.x                                     ║
║                            │                                         ║
║  LAYER 1: VEHICLE GATEWAY  ▼                                        ║
║  ┌───────────────────────────────────────────┐                      ║
║  │  ESP32-S3 Gateway (~$85)                  │                      ║
║  │  ┌─────────┐ ┌─────────┐ ┌──────────┐   │                      ║
║  │  │BLE Scan │ │J1939 CAN│ │Edge ML   │   │                      ║
║  │  │(5 nodes)│ │(free OEM│ │(TFLite)  │   │                      ║
║  │  │         │ │ data)   │ │          │   │                      ║
║  │  └────┬────┘ └────┬────┘ └────┬─────┘   │                      ║
║  │       └───────────┴───────────┘          │                      ║
║  │  ┌──────┐ ┌──────┐ ┌─────┐ ┌─────────┐  │                      ║
║  │  │LoRa  │ │LTE   │ │GPS  │ │microSD  │  │                      ║
║  │  │SX1262│ │Cat-M1│ │     │ │32GB buf │  │                      ║
║  │  └──┬───┘ └──┬───┘ └─────┘ └─────────┘  │                      ║
║  └─────┼────────┼───────────────────────────┘                      ║
║        │        │                                                    ║
║  LAYER 2: SITE INFRASTRUCTURE                                       ║
║  ┌─────▼────────▼───────────────────────────┐                      ║
║  │  LoRaWAN Gateways (2-4x RAK WisGate)     │                      ║
║  │  ChirpStack Network Server                │                      ║
║  │  Edge Server (optional: Greengrass+Grafana)│                     ║
║  │  Starlink / VSAT Backhaul                 │                      ║
║  └──────────────────┬────────────────────────┘                      ║
║                     │ Internet                                       ║
║  LAYER 3: CLOUD     ▼                                               ║
║  ┌───────────────────────────────────────────┐                      ║
║  │  AWS IoT Core → Rules Engine              │                      ║
║  │    ├→ Timestream (time-series data)       │                      ║
║  │    ├→ Lambda (alerts, transforms)         │                      ║
║  │    ├→ S3 (archive, ML training data)      │                      ║
║  │    └→ SageMaker (model training)          │                      ║
║  │  DynamoDB | Cognito | API Gateway | SNS   │                      ║
║  └──────────────────┬────────────────────────┘                      ║
║                     │ REST + WebSocket                               ║
║  LAYER 4: APPS      ▼                                               ║
║  ┌──────────┐ ┌──────────┐ ┌──────────────┐                        ║
║  │Mobile App│ │Web Dash  │ │M+H ERP       │                        ║
║  │(Capacitor│ │(React +  │ │Integration   │                        ║
║  │ offline) │ │ Grafana) │ │(Parts/Orders)│                        ║
║  └──────────┘ └──────────┘ └──────────────┘                        ║
╚═══════════════════════════════════════════════════════════════════════╝
```

---

## 3. Layer 0: Sensor Nodes

### Design Philosophy
Every sensor node is a self-contained, battery-powered BLE beacon. No wiring, no SIM card, no configuration. Mount it, scan the QR code, done.

### Sensor Node Specifications

#### 3.1 Air Filter Node
- **Purpose:** Monitor air filter restriction and operating environment
- **Sensors:**
  - Honeywell ABPDRRV001PD2A3 differential pressure sensor (0–1 psi, ±0.25% accuracy)
  - Sensirion SHTC3 temperature/humidity sensor
- **Mounting:** Hose clamp on air filter housing outlet port (upstream vs downstream pressure taps via silicone tubing)
- **MCU:** Nordic nRF52840 (BLE 5.x Long Range, ARM Cortex-M4F, 256KB RAM)
- **Power:** CR123A lithium battery (1,550 mAh), 3-year life at 1-minute sampling
- **Enclosure:** IP67 glass-filled nylon, 60mm x 40mm x 25mm
- **TinyML:** On-chip anomaly detection (filter bypass, sudden restriction change)
- **BOM:** ~$35

#### 3.2 Hydraulic Filter Node
- **Purpose:** Monitor hydraulic filter condition and fluid contamination
- **Sensors:**
  - MEMS differential pressure sensor (0–5 bar range)
  - IR LED + photodiode turbidity sensor (contamination proxy, replaces $1,800 particle counter)
  - NTC thermistor (hydraulic fluid temperature)
- **Mounting:** Thread into existing filter housing gauge port (1/4" BSP adapter included)
- **MCU:** nRF52840
- **Power:** CR123A, 3-year life
- **Enclosure:** IP67 stainless steel housing (hydraulic environment rated)
- **BOM:** ~$45

#### 3.3 Engine Vibration Node
- **Purpose:** Detect engine/drivetrain anomalies via vibration and acoustic signatures
- **Sensors:**
  - Analog Devices ADXL355 3-axis MEMS accelerometer (±8g, 20-bit resolution, ultra-low noise)
  - Knowles SPH0641LU4H-1 ultrasonic MEMS microphone
  - NTC thermistor (engine surface temperature)
- **Mounting:** Neodymium magnetic mount on engine block (50kg pull force, no drilling)
- **MCU:** nRF52840
- **Power:** CR123A, 2-year life (higher power due to vibration sampling at 1kHz bursts)
- **Enclosure:** IP67 die-cast aluminum with thermal pad
- **TinyML:** Vibration RMS trending, bearing fault frequency detection
- **BOM:** ~$50

#### 3.4 Coolant/Fluid Node
- **Purpose:** Monitor coolant system health
- **Sensors:**
  - NTC thermistor (coolant temperature, cross-validated against J1939 ECU reading)
  - IR turbidity sensor (coolant contamination/degradation)
- **Mounting:** Clamp-on to coolant hose (spring-loaded saddle clamp, no hose cut required)
- **MCU:** nRF52840
- **Power:** CR123A, 3-year life
- **Enclosure:** IP67 glass-filled nylon
- **BOM:** ~$30

#### 3.5 Fuel Filter Node
- **Purpose:** Monitor fuel filter restriction
- **Sensors:**
  - MEMS differential pressure sensor (0–2 bar range)
  - NTC thermistor (fuel temperature)
- **Mounting:** Clamp on fuel filter housing (upstream/downstream pressure taps)
- **MCU:** nRF52840
- **Power:** CR123A, 3-year life
- **Enclosure:** IP67 glass-filled nylon, ATEX-consideration design (no sparking components)
- **BOM:** ~$35

### Common Node Features
- **BLE Protocol:** Custom GATT service (M+H UUID) advertising 20-byte payload every 60 seconds
- **Payload format:** `[node_id:4][sensor_data:12][anomaly_flag:1][battery_%:1][seq:2]`
- **Provisioning:** QR code on enclosure encodes device ID + BLE MAC + calibration data
- **OTA Updates:** Firmware updates via BLE DFU from gateway (Nordic DFU protocol)
- **LED indicator:** Single RGB LED — green (OK), amber (low battery), red (fault)
- **Operating range:** -40°C to +85°C, vibration rated to 20g

---

## 4. Layer 1: Vehicle Gateway

### Purpose
One gateway per vehicle serves as the central hub: collects BLE sensor data, reads J1939 CAN bus, runs edge ML, and transmits to site infrastructure via LoRa or LTE.

### Hardware Specification

| Component | Part | Purpose |
|-----------|------|---------|
| MCU | ESP32-S3-WROOM-1 (dual-core 240MHz, 512KB SRAM, 8MB PSRAM) | Main processor, BLE + Wi-Fi integrated |
| CAN Transceiver | MCP2562FD | J1939 CAN bus interface (500 kbps) |
| LoRa Module | Semtech SX1262 (920-925 MHz) | Site-wide uplink, 2-15km range |
| LTE Modem | Quectel BG96 (Cat-M1/NB-IoT/GNSS) | Cellular fallback + GPS |
| GPS | u-blox NEO-M8N (via BG96 GNSS) | Vehicle location tracking |
| Storage | 32GB microSD (industrial grade, -40 to +85°C) | Store-and-forward buffer (30 days) |
| Power | TI TPS562201 DC-DC buck (12-32V to 5V/3.3V) | Vehicle power (24V nominal) |
| Connector | Deutsch DT04-4P | Waterproof power + CAN connection |
| Enclosure | IP67 die-cast aluminum, 120mm x 80mm x 40mm | Engine bay rated |

### BOM: ~$85 (production volume 1,000+)

### Gateway Software Stack

```
┌─────────────────────────────────────────┐
│           Application Layer              │
│  ┌──────────┐ ┌───────────┐ ┌────────┐ │
│  │BLE Scanner│ │J1939      │ │Alert   │ │
│  │& Collector│ │Decoder    │ │Engine  │ │
│  └─────┬─────┘ └─────┬─────┘ └───┬────┘ │
│        └──────────────┴───────────┘      │
│                    │                      │
│  ┌─────────────────▼─────────────────┐   │
│  │    Data Fusion & Edge ML           │   │
│  │    TensorFlow Lite Micro           │   │
│  │    - Filter life prediction        │   │
│  │    - Vibration anomaly detection   │   │
│  │    - Multi-sensor correlation      │   │
│  └─────────────────┬─────────────────┘   │
│                    │                      │
│  ┌────────┐ ┌──────▼──────┐ ┌──────────┐│
│  │LoRaWAN │ │Store &      │ │MQTT/LTE  ││
│  │Class C │ │Forward      │ │Fallback  ││
│  │(SX1262)│ │(microSD)    │ │(BG96)    ││
│  └────────┘ └─────────────┘ └──────────┘│
│                                          │
│           FreeRTOS / Zephyr RTOS         │
└─────────────────────────────────────────┘
```

### J1939 Parameters Decoded (Free Data)

| PGN | SPN | Parameter | Use |
|-----|-----|-----------|-----|
| 61444 | 190 | Engine Speed (RPM) | Load correlation |
| 61444 | 513 | Engine Torque (%) | Load factor for filter life model |
| 65262 | 110 | Coolant Temperature | Cross-validate coolant sensor |
| 65262 | 175 | Oil Temperature | Oil filter stress indicator |
| 65263 | 100 | Engine Oil Pressure | Oil system health |
| 65263 | 94 | Fuel Delivery Pressure | Fuel filter restriction indicator |
| 65270 | 106 | Intake Manifold Pressure | Air filter restriction (direct!) |
| 65257 | 250 | Total Fuel Used | Operating hours correlation |
| 65226 | -- | Active DTCs (DM1) | Fault code monitoring |
| 65227 | -- | Previously Active DTCs (DM2) | Maintenance history |

**Key insight:** Intake manifold pressure (PGN 65270, SPN 106) is already a direct indicator of air filter restriction, available for free via CAN bus. Combined with the external DP sensor, this provides redundant air filter monitoring with higher confidence.

### Connectivity Priority

```
1. LoRaWAN (preferred) — zero recurring cost, 2-15km range
   ├── If LoRaWAN gateway in range → transmit via LoRa
   │
2. LTE Cat-M1 (fallback) — single SIM per GATEWAY (not per sensor)
   ├── If no LoRa → transmit via cellular
   │
3. Store & Forward (offline) — 32GB microSD buffer
   └── If no connectivity → buffer to SD, upload when connected
```

**Critical distinction from NB-IoT approach:** Only 1 SIM per vehicle (in the gateway), not 5 SIMs (one per sensor). For a 50-vehicle fleet, this means 50 SIMs maximum vs. 250 SIMs — and with LoRaWAN, potentially zero SIMs if site coverage is complete.

---

## 5. Layer 2: Site Infrastructure

### LoRaWAN Network

| Component | Specification | Qty per Site | Unit Cost |
|-----------|--------------|-------------|-----------|
| Gateway | RAK WisGate Edge Pro (RAK7289CV2) | 2-4 | $372 |
| Antenna | 6dBi fiberglass omni (920-925 MHz) | 2-4 | $45 |
| Mounting | Pole mount kit + lightning arrestor | 2-4 | $60 |
| Power | PoE (Cat5 from building) or solar kit ($200) | 2-4 | Varies |

**Coverage:** Each gateway covers 2-15 km line-of-sight. In open-pit mining terrain, 3 gateways placed on elevated positions (maintenance buildings, headframes, stockpile crests) provide complete site coverage.

**Network Server:** ChirpStack v4 (open-source, self-hosted)
- Runs on edge server or Raspberry Pi 5
- Handles device join, data deduplication, downlink scheduling
- Forwards decoded payloads to AWS IoT Core via MQTT bridge

### Edge Server (Optional, for Large Sites)

| Component | Specification |
|-----------|--------------|
| Hardware | Intel NUC 13 Pro or Raspberry Pi 5 (8GB) |
| OS | Ubuntu 22.04 LTS |
| Services | ChirpStack, AWS Greengrass, InfluxDB, Grafana |
| Purpose | Local processing when internet is down |
| Storage | 1TB NVMe (6 months of fleet data locally) |

The edge server enables full dashboard functionality even during internet outages — critical for remote mine sites where satellite connectivity can be intermittent.

### Internet Backhaul Options

| Option | Bandwidth | Latency | Monthly Cost | Best For |
|--------|-----------|---------|-------------|----------|
| Starlink Business | 100-400 Mbps | 25-50ms | ~$250/mo | Primary for most sites |
| GEO VSAT | 2-50 Mbps | 600ms+ | $500-2,000/mo | Guaranteed SLA sites |
| Existing site fiber/LTE | Varies | Low | Included | Sites with connectivity |

**Data volume is minimal:** 50-vehicle fleet generates ~12 MB/day — trivially small for any backhaul option.

---

## 6. Layer 3: Cloud Platform

### AWS Architecture

```
                    ┌──────────────────┐
                    │   IoT Core       │
                    │   (MQTT Broker)  │
                    │   Device Shadows │
                    │   Jobs (OTA)     │
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │  IoT Rules Engine │
                    │  (SQL routing)    │
                    └──┬─────┬─────┬───┘
                       │     │     │
              ┌────────▼┐ ┌──▼───┐ ┌▼────────┐
              │Timestream│ │Lambda│ │   S3    │
              │(TSDB)    │ │      │ │(archive)│
              │          │ │Alert │ │ML data  │
              │Sensor    │ │eval  │ │Firmware │
              │readings  │ │Trans-│ │         │
              │Predictions││form  │ │         │
              └──────────┘ └──┬───┘ └─────────┘
                              │
                    ┌─────────▼────────┐
                    │    DynamoDB       │
                    │  ─────────────    │
                    │  Devices table    │
                    │  Vehicles table   │
                    │  Users table      │
                    │  Fleet config     │
                    │  Filter catalog   │
                    │  Work orders      │
                    │  Alerts history   │
                    └─────────┬────────┘
                              │
              ┌───────────────┼───────────────┐
              │               │               │
        ┌─────▼─────┐  ┌─────▼─────┐  ┌──────▼──────┐
        │  Cognito   │  │API Gateway│  │  SageMaker  │
        │  (Auth)    │  │(REST+WS)  │  │  (ML Train) │
        │  RBAC      │  │           │  │             │
        └───────────┘  └─────┬─────┘  └─────────────┘
                             │
                    ┌────────▼─────────┐
                    │   SNS / SES      │
                    │   Push / Email   │
                    │   SMS alerts     │
                    └──────────────────┘
```

### Key Design Decisions

1. **Timestream over RDS/InfluxDB:** Native AWS integration with IoT Core, automatic data lifecycle (hot/warm/cold storage tiers), serverless pricing by ingestion volume. At 12MB/day, cost is minimal.

2. **DynamoDB over PostgreSQL:** Serverless, zero-admin, scales to any fleet size without provisioning. Filter catalog and device registry are key-value lookups — perfect fit.

3. **Lambda over EC2 for processing:** Event-driven, scales to zero when no data flowing, no servers to manage. Alert evaluation runs in <100ms per invocation.

4. **Cognito for auth:** Built-in RBAC (Fleet Manager, Technician, M+H Support, Admin roles), supports SSO/SAML for Enterprise tier, handles mobile auth flows natively.

### API Design

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/fleet/{fleetId}/vehicles` | GET | List all vehicles with current status |
| `/vehicle/{vehicleId}/sensors` | GET | Current sensor readings + predictions |
| `/vehicle/{vehicleId}/history` | GET | Historical time-series data |
| `/vehicle/{vehicleId}/dtcs` | GET | Active and historical fault codes |
| `/fleet/{fleetId}/alerts` | GET | Prioritized alert list |
| `/workorders` | POST/GET | Create and manage work orders |
| `/parts/search` | GET | M+H filter catalog search + cross-reference |
| `/parts/order` | POST | Place parts order |
| `/fleet/{fleetId}/tco` | GET | TCO analytics and projections |
| `/ws/realtime` | WebSocket | Live data stream for dashboard |

---

## 7. Layer 4: Application Layer

### Mobile App (Primary Interface)

**Framework:** Capacitor (React frontend + native iOS/Android shell)
**Offline Engine:** RxDB with SQLite adapter (SQLCipher encrypted)
**Sync:** CouchDB-compatible pull-push replication, auto-sync on reconnect

#### Screen Flow

```
┌─────────────────────────────────────────┐
│              LOGIN / AUTH                │
│         (Cognito, biometric)            │
└─────────────────┬───────────────────────┘
                  │
┌─────────────────▼───────────────────────┐
│           FLEET OVERVIEW                 │
│  ┌─────────────────────────────────┐    │
│  │  MAP VIEW (GPS positions)       │    │
│  │  ● Green = OK                   │    │
│  │  ● Amber = Warning              │    │
│  │  ● Red = Critical               │    │
│  └─────────────────────────────────┘    │
│  ┌─────────────────────────────────┐    │
│  │  HEALTH GRID (sortable)         │    │
│  │  Vehicle | Status | Next Service│    │
│  │  HT-001  | ● OK   | 14 days    │    │
│  │  EX-003  | ● WARN | 3 days     │    │
│  │  DZ-007  | ● CRIT | NOW        │    │
│  └─────────────────────────────────┘    │
└──┬──────────┬──────────┬───────────┬────┘
   │          │          │           │
   ▼          ▼          ▼           ▼
┌──────┐ ┌────────┐ ┌────────┐ ┌──────────┐
│Vehicle│ │Alerts &│ │Parts & │ │TCO       │
│Detail │ │Work    │ │Inventory│ │Dashboard │
│       │ │Orders  │ │        │ │          │
└──┬────┘ └────────┘ └────────┘ └──────────┘
   │
   ├── Sensor Readings (live gauges)
   ├── Filter Health (remaining life bars)
   ├── J1939 Engine Data
   ├── DTC Fault Codes
   ├── Maintenance History
   └── DP Trend Charts
```

#### Key UX Principles for Mining Environments
1. **Large touch targets** (min 48px) — operators wear gloves
2. **High-contrast color scheme** — readable in direct sunlight
3. **Minimal text, maximum visual** — gauges, traffic lights, progress bars
4. **3-tap maximum** to any critical action (alert → detail → order part)
5. **Offline-first** — every screen works without internet, stale data clearly marked
6. **Shift handover view** — summary of fleet status changes during previous shift

#### Offline Capability

| Function | Offline | Details |
|----------|---------|---------|
| View fleet status | Yes | Last-synced data with timestamp |
| View sensor readings (on-site via BLE) | Yes | Direct BLE connection to gateway |
| Create work orders | Yes | Queued, syncs when online |
| Browse parts catalog | Yes | Full catalog cached locally (~50MB) |
| View maintenance history | Yes | Last 90 days cached |
| Receive alerts | Partial | Edge-generated alerts via BLE; cloud alerts sync later |
| Place parts orders | Queued | Order created offline, submitted on reconnect |

### Web Dashboard (Secondary Interface)

**Framework:** React SPA with embedded Grafana panels
**Purpose:** Office-based fleet management, deep analytics, admin functions

**Additional features beyond mobile:**
- Fleet-wide Grafana dashboards (DP trends, vibration spectra, fleet utilization heatmaps)
- Bulk vehicle management (import/export fleet configs)
- User and role administration
- Subscription and billing management
- Report generation (PDF/CSV export)
- API key management for ERP integration

---

## 8. Data Flow Architecture

### Normal Operation (Online)

```
STEP 1: Sensor Sampling (every 60 seconds)
  Sensor node wakes → reads DP/vibration/temp/turbidity
  → runs TinyML anomaly score (nRF52840, <5ms)
  → BLE advertises 20-byte data packet

STEP 2: Gateway Collection (every 60 seconds)
  Gateway BLE scanner receives packets from all 5 nodes
  → reads J1939 CAN bus (engine hours, oil pressure,
     coolant temp, intake restriction, DTCs, fuel rate, RPM)
  → fuses sensor + CAN data
  → runs TFLite filter-life model (remaining hours estimate)
  → packages JSON payload:
    {
      "vehicle_id": "HT-001",
      "timestamp": "2026-04-15T08:30:00Z",
      "gps": {"lat": -23.5505, "lon": 119.7731},
      "sensors": {
        "air_filter":   {"dp_kpa": 2.3, "temp_c": 42, "rh": 35, "anomaly": 0},
        "hyd_filter":   {"dp_bar": 1.8, "turbidity": 45, "temp_c": 65, "anomaly": 0},
        "engine_vib":   {"rms_g": 2.1, "peak_freq_hz": 120, "temp_c": 95, "anomaly": 0},
        "coolant":      {"temp_c": 88, "turbidity": 12, "anomaly": 0},
        "fuel_filter":  {"dp_kpa": 15, "temp_c": 38, "anomaly": 0}
      },
      "j1939": {
        "engine_rpm": 1800,
        "engine_load_pct": 72,
        "oil_pressure_kpa": 380,
        "coolant_temp_c": 87,
        "intake_restriction_kpa": 3.1,
        "fuel_rate_lph": 85,
        "total_hours": 12450,
        "active_dtcs": []
      },
      "predictions": {
        "air_filter_remaining_hrs": 340,
        "hyd_filter_remaining_hrs": 580,
        "fuel_filter_remaining_hrs": 210,
        "anomaly_score": 0.12
      },
      "alerts": []
    }

STEP 3: Transmission
  Gateway → LoRaWAN uplink (preferred, SF7-SF10 adaptive)
  OR Gateway → LTE Cat-M1 MQTT publish (fallback)

STEP 4: Site Infrastructure
  LoRaWAN GW → ChirpStack (decode) → MQTT bridge → AWS IoT Core
  OR LTE → AWS IoT Core directly

STEP 5: Cloud Processing
  IoT Rules Engine routes to:
  ├── Timestream: store time-series (sensor + prediction data)
  ├── Lambda: evaluate alert rules, update device shadow
  ├── S3: archive raw payload (compliance + ML training)
  └── DynamoDB: update vehicle current-state record

STEP 6: Alert Evaluation (Lambda, <100ms)
  IF filter_remaining_hrs < threshold:
    → Create alert in DynamoDB
    → Push notification via SNS (mobile push + email)
    → Update device shadow (alert state)
  IF active_dtcs not empty:
    → Cross-reference DTC with M+H filter catalog
    → Suggest relevant filter replacement

STEP 7: Application Update
  Mobile app receives push notification
  OR polls API on app open
  OR receives WebSocket update (if connected)
  Dashboard reflects new data within 2-5 seconds
```

### Offline Operation

```
STEP 1-2: Same as above (sensors and gateway operate normally)

STEP 3: No connectivity detected
  Gateway writes payload to microSD buffer (FIFO)
  Buffer capacity: 32GB = ~30 days at 1-minute intervals

STEP 4: Mobile app (on-site)
  Technician's phone connects directly to gateway via BLE
  → Reads live sensor data and predictions
  → No cloud needed for on-site inspection

STEP 5: Connectivity restored
  Gateway detects LoRaWAN/LTE link
  → Bulk uploads buffered data (oldest first, background)
  → Mobile app syncs local RxDB with cloud (pull-push)
  → Cloud processes backlog, generates any missed alerts
```

### Data Volume Estimates

| Source | Frequency | Payload | Per Vehicle/Day | 50 Vehicles/Day |
|--------|-----------|---------|-----------------|-----------------|
| 5 BLE sensors | 1/min each | 20 bytes | 144 KB | 7.2 MB |
| J1939 CAN (10 PGNs) | Aggregated 1/min | 50 bytes | 72 KB | 3.6 MB |
| GPS | 1/min | 16 bytes | 23 KB | 1.2 MB |
| Edge ML predictions | 1/hour | 100 bytes | 2.4 KB | 120 KB |
| **Total** | | | **~241 KB/day** | **~12 MB/day** |

Annual storage for 50 vehicles: **~4.4 GB** — trivially small and inexpensive.

---

## 9. Predictive Maintenance Engine

### ML Model Architecture

```
┌─────────────────────────────────────────────────────────┐
│                TIER 1: ON-SENSOR (TinyML)                │
│  nRF52840 (256KB RAM)                                    │
│  Model: Lightweight anomaly detector                     │
│  Input: Last 10 readings (DP, temp, vibration RMS)       │
│  Output: Binary anomaly flag (0/1)                       │
│  Inference: <5ms, ~50μA per inference                    │
│  Purpose: Immediate edge alerting, reduce false uploads  │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│              TIER 2: ON-GATEWAY (TFLite Micro)           │
│  ESP32-S3 (512KB SRAM + 8MB PSRAM)                      │
│  Model: Filter Remaining Useful Life (RUL) predictor     │
│  Input: Sensor fusion (DP trends + J1939 engine load +   │
│         operating hours + ambient conditions)             │
│  Output: Remaining hours per filter type                  │
│  Inference: ~150ms                                        │
│  Purpose: Per-vehicle predictive maintenance scheduling  │
└────────────────────────┬────────────────────────────────┘
                         │
┌────────────────────────▼────────────────────────────────┐
│              TIER 3: CLOUD (SageMaker)                    │
│  Model: Fleet-wide optimization + model retraining       │
│  Input: All vehicles' historical data + maintenance logs │
│  Output: Optimal fleet maintenance schedule,              │
│          updated RUL model weights, fleet benchmarks     │
│  Training: Weekly batch on accumulated data               │
│  Purpose: Continuous improvement + fleet-level insights  │
└─────────────────────────────────────────────────────────┘
```

### Filter Life Prediction Model

**Algorithm:** Gradient Boosted Trees (XGBoost), quantized to TFLite Micro for gateway deployment

**Features (per filter type):**
1. Current differential pressure (DP)
2. DP rate of change (slope over last 24 hours)
3. Cumulative operating hours since last replacement
4. Average engine load factor (from J1939)
5. Ambient temperature (affects fluid viscosity)
6. Ambient humidity (affects air filter dust loading)
7. Vibration RMS (correlates with contaminant generation)
8. Fluid turbidity trend (hydraulic/coolant)

**Target:** Hours until DP reaches replacement threshold (OEM-specified or learned)

**Training data strategy for prototype:**
1. Synthetic data generated from M+H filter performance curves (publicly available in product datasheets)
2. Calibrated against known filter replacement intervals per equipment type
3. Augmented with real sensor data collected during prototype testing
4. Post-deployment: continuous learning from actual replacement events (supervised signal)

### Alert Logic

| Alert Level | Condition | Action |
|-------------|-----------|--------|
| **INFO** | Filter at 60% life remaining | Dashboard indicator turns amber |
| **WARNING** | Filter at 20% life remaining (~72 hrs) | Push notification + work order suggestion |
| **CRITICAL** | Filter at 5% life remaining OR anomaly detected | Push + SMS + escalation to fleet manager |
| **FAULT** | J1939 DTC related to filtration system | Immediate alert + M+H part suggestion |

---

## 10. Deployment Approach

### Per-Vehicle Installation (30 Minutes, No Special Tools)

```
PHASE 1: Gateway Install (5 minutes)
─────────────────────────────────────
  ① Locate J1939 diagnostic port (standard 9-pin Deutsch connector,
     present on all off-highway equipment, usually under dash or in
     engine bay access panel)
  ② Plug pre-made Y-harness into diagnostic port
     (pass-through so existing diagnostics still work)
  ③ Mount gateway via magnetic plate or 2x self-tapping screws
  ④ Gateway powers on automatically from vehicle 24V
  ⑤ Green LED = CAN bus connection established

PHASE 2: Sensor Node Install (20 minutes, ~4 min each)
──────────────────────────────────────────────────────
  For each of 5 sensor nodes:
  ① Identify mounting location (illustrated in quick-start guide
     with photos per equipment model)
  ② Clean surface, attach node:
     - Magnetic mount: press onto engine block (vibration node)
     - Hose clamp: snap onto filter housing (air, fuel, coolant)
     - Thread-in: screw into gauge port (hydraulic)
  ③ Node LED blinks blue = BLE advertising

PHASE 3: App Provisioning (5 minutes)
──────────────────────────────────────
  ① Open FilterIQ app → "Add Vehicle"
  ② Scan QR code on gateway → app connects via BLE
  ③ Scan QR code on each sensor node (5 scans)
  ④ Select vehicle make/model from dropdown (or scan VIN plate)
  ⑤ App auto-discovers all BLE nodes, confirms connectivity
  ⑥ App pushes vehicle config to cloud
  ⑦ Dashboard shows new vehicle within 60 seconds
  ⑧ DONE ✓
```

### What's in the Box (Per-Vehicle Kit)

```
┌─────────────────────────────────────┐
│  FilterIQ Vehicle Sensor Kit        │
│                                      │
│  □ 1x Vehicle Gateway               │
│  □ 1x Magnetic mounting plate        │
│  □ 1x J1939 Y-harness (9-pin)       │
│  □ 1x Air Filter Sensor Node        │
│  □ 1x Hydraulic Filter Sensor Node  │
│  □ 1x Engine Vibration Sensor Node  │
│  □ 1x Coolant Sensor Node           │
│  □ 1x Fuel Filter Sensor Node       │
│  □ 5x Hose clamps (assorted sizes)  │
│  □ 1x Quick-Start Guide (laminated) │
│  □ 1x QR Code Card (all devices)    │
│                                      │
│  Total weight: ~800g                 │
│  Kit cost: $399                      │
└─────────────────────────────────────┘
```

### Site Infrastructure Setup (2-4 Hours)

```
① Mount LoRaWAN gateways on elevated positions (2-4 units)
② Connect to PoE switch or solar power kit
③ Connect Ethernet to site network / Starlink terminal
④ On edge server (or Pi), run:
   $ curl -sL https://filteriq.io/setup | bash
   (installs ChirpStack + MQTT bridge to AWS, auto-configures)
⑤ Gateways appear in ChirpStack console within 2 minutes
⑥ Vehicle gateways auto-join LoRaWAN network (OTAA, pre-provisioned)
⑦ DONE ✓ — entire site operational
```

### Fleet Onboarding Timeline

| Fleet Size | Technicians | Duration |
|-----------|-------------|----------|
| 5 vehicles (pilot) | 1 | 1 day |
| 20 vehicles | 2 | 2 days |
| 50 vehicles | 2 | 4 days |
| 100 vehicles | 4 | 4 days |
| 200 vehicles | 4 | 8 days |

---

## 11. Subscription Model

### Tier Structure

| Feature | MONITOR | PREDICT | ENTERPRISE |
|---------|---------|---------|------------|
| **Price** | **$25/veh/mo** | **$45/veh/mo** | **$75/veh/mo** |
| Real-time sensor dashboard | ✓ | ✓ | ✓ |
| J1939 engine data display | ✓ | ✓ | ✓ |
| GPS fleet map | ✓ | ✓ | ✓ |
| Threshold-based alerts | ✓ | ✓ | ✓ |
| Filter status (green/amber/red) | ✓ | ✓ | ✓ |
| Mobile app + web dashboard | ✓ | ✓ | ✓ |
| Offline mode | ✓ | ✓ | ✓ |
| **ML filter life prediction** | | ✓ | ✓ |
| **Vibration anomaly detection** | | ✓ | ✓ |
| **Fluid contamination trending** | | ✓ | ✓ |
| **Work order management** | | ✓ | ✓ |
| **M+H parts catalog + ordering** | | ✓ | ✓ |
| **TCO analytics** | | ✓ | ✓ |
| **ERP API access** | | ✓ | ✓ |
| **Fleet-wide schedule optimization** | | | ✓ |
| **Inventory auto-reorder** | | | ✓ |
| **LS&E integration** (water/air) | | | ✓ |
| **Environmental compliance** | | | ✓ |
| **Custom ML models** | | | ✓ |
| **Dedicated M+H support engineer** | | | ✓ |
| **SSO/SAML** | | | ✓ |
| Data retention | 30 days | 1 year | 5 years |
| Max vehicles | 50 | 200 | Unlimited |

### Hardware Options

| Option | Terms | Best For |
|--------|-------|----------|
| **Buy Outright** | $399/vehicle + site infra at cost | Capex-preference customers |
| **Hardware-as-a-Service** | +$15/veh/mo (24-month commitment) | Opex-preference, low barrier |
| **Starter Kit** | $1,999 (5 vehicles + 1 LoRa GW) | Pilot/evaluation |

### Revenue Projection (Per Mining Site)

| Scenario | Fleet | Tier | Monthly Revenue | Annual Revenue |
|----------|-------|------|-----------------|----------------|
| Small pilot | 10 vehicles | MONITOR | $250 | $3,000 |
| Medium site | 50 vehicles | PREDICT | $2,250 | $27,000 |
| Large site | 200 vehicles | PREDICT | $9,000 | $108,000 |
| Enterprise site | 200 vehicles | ENTERPRISE | $15,000 | $180,000 |

**Plus:** M+H filter sales uplift from integrated ordering (estimated 15-25% increase in per-account filter spend through reduced competitor switching and automated reordering).

---

## 12. Security Architecture

### Device Security
- **Sensor nodes:** BLE bonding with gateway (encrypted link), no direct internet exposure
- **Gateway:** Unique X.509 certificate per device, provisioned at factory, stored in ESP32 secure enclave
- **LoRaWAN:** AES-128 encryption (network + application session keys), OTAA join with unique DevEUI/AppKey
- **LTE:** MQTT over TLS 1.3 to AWS IoT Core

### Cloud Security
- **Authentication:** AWS Cognito with MFA, role-based access control
- **API:** API Gateway with JWT token validation, rate limiting
- **Data at rest:** AES-256 encryption (Timestream, DynamoDB, S3 default encryption)
- **Data in transit:** TLS 1.3 everywhere
- **Network:** VPC with private subnets for backend services, WAF on API Gateway

### Mobile App Security
- **Local storage:** SQLCipher encryption (AES-256) for RxDB/SQLite
- **Authentication:** Cognito tokens with biometric unlock option
- **Certificate pinning:** Prevents MITM attacks on API calls

### Compliance
- **IEC 62443:** Industrial automation security framework alignment
- **GDPR/PDPA:** Data minimization, user consent management, right to deletion
- **SOC 2 Type II:** Target for production deployment (AWS inherits)

---

## 13. Scalability Considerations

### Horizontal Scaling

| Dimension | Approach |
|-----------|----------|
| More vehicles per site | Add sensor kits; LoRaWAN handles thousands of devices per gateway |
| More sites | Each site gets own LoRaWAN network; cloud is multi-tenant by design |
| More data | Timestream auto-scales; Lambda scales to thousands of concurrent invocations |
| More users | Cognito + API Gateway handle millions of authenticated users |
| Global deployment | AWS multi-region; LoRa frequency plans per country (EU868, US915, AS923, AU915) |

### From Prototype to Production

| Phase | Timeline | Scale |
|-------|----------|-------|
| Prototype | Month 0-6 | 2-5 vehicles, 1 site (Singapore demo) |
| Pilot | Month 6-12 | 20-50 vehicles, 2-3 sites |
| Production v1 | Month 12-18 | 200+ vehicles, 10+ sites |
| Scale | Month 18+ | Thousands of vehicles, global |

### Technology Portability
- **LoRa frequency:** Pre-configured profiles per region (AS923 for Singapore/Australia, AU915 for Americas, EU868 for Europe). Gateway auto-selects based on GPS.
- **Cloud:** Architecture is AWS-native but could migrate to Azure IoT Hub with minimal refactoring (MQTT is standard).
- **Equipment types:** J1939 is universal across all off-highway OEMs. Sensor mounting adapters available per equipment model (CAT, Komatsu, Hitachi, etc.).

---

## 14. Key Differentiators

### vs. Donaldson Filter Minder Connect
| Aspect | Filter Minder | FilterIQ |
|--------|--------------|----------|
| Filter types monitored | Air, fuel, oil, hydraulic | Same + coolant + vibration + acoustic |
| Connectivity | Per-sensor cellular (Geotab) | BLE to gateway (zero per-sensor cost) |
| OEM integration | Geotab only | J1939 direct + AEMP 2.0 API |
| Fleet management | Via Geotab (third-party) | Native, purpose-built for mining |
| Offline capability | Limited | Full offline-first with 30-day buffer |
| Parts ordering | None | Integrated M+H catalog + one-tap order |
| LS&E cross-sell | None | Water + air filtration monitoring |
| Recurring cost | Higher (per-sensor SIM) | Lower (no per-sensor SIM) |

### vs. OEM Telematics (Cat VisionLink, Komatsu KOMTRAX)
| Aspect | OEM Telematics | FilterIQ |
|--------|---------------|----------|
| Multi-brand fleet | No (brand-siloed) | Yes (OEM-agnostic via J1939) |
| Filtration focus | Generic filter hours counter | Condition-based DP + ML prediction |
| Aftermarket integration | OEM parts only | M+H cross-reference catalog |
| Deployment | Factory-installed or dealer | 30-min self-install |
| Cost | $150K-$880K/year | $15K-$90K/year |

### Unique Value Propositions
1. **Zero per-sensor recurring cost** — BLE + LoRa eliminates $9K+/year for 50-vehicle fleets
2. **30-minute plug-and-play install** — no specialist, no downtime, no wiring
3. **OEM-agnostic mixed fleet support** — J1939 is universal
4. **M+H filtration domain expertise** — cross-reference database is an unassailable moat
5. **Offline-first architecture** — works in the deepest mine pit
6. **Alert-to-order in 2 taps** — drives M+H filter revenue organically
7. **LS&E cross-sell** — only M+H can bridge filtration + water + air monitoring
8. **Edge ML** — predictions available even without cloud connectivity

---

*End of Architecture Document*
