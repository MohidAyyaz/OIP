# Mobile-First, Offline-Capable Platforms & Cloud Architecture for Mining

**Date:** 2026-03-30
**Purpose:** Reference document for FilterIQ proposal development

---

## 1. Offline-First Mobile App Approaches

### PWA vs Native vs Hybrid

| Approach | Cost | Offline | Hardware Access | Recommendation |
|----------|------|---------|-----------------|----------------|
| **PWA** | Low (single codebase) | Good (service workers) | Limited (no BLE) | Good for web dashboard |
| **Native** (Swift/Kotlin) | High (2 codebases) | Full | Full (BLE, CAN) | Overkill unless deep HW needed |
| **Hybrid (Capacitor)** | Medium (single codebase) | Full | Full (via plugins) | **Best fit for FilterIQ** |

**Recommended: Capacitor** (React frontend + native iOS/Android shell)
- Write web code (React), wrap in native shell for device API access
- Deploy as PWA simultaneously
- SQLCipher-encrypted SQLite via @capacitor-community/sqlite
- BLE access via Capacitor BLE plugin (needed for direct gateway connection)
- Gap vs native: <10% perceivable UX difference

### Offline Data Sync Strategies

| Strategy | Best For | Trade-offs |
|----------|---------|------------|
| **CRDTs** (Automerge 2.0, Yjs) | Multi-user collaborative editing | Higher storage overhead, complex |
| **Event Sourcing** | Audit trails, compliance | Requires event replay, larger storage |
| **Last-Write-Wins** | Simple sensor data, status updates | Data loss risk on conflicts |
| **WatermelonDB pull-push** | Master/replica with per-column client-wins | Server as source of truth |

**Recommended: RxDB** with SQLite adapter
- Offline-capable replication, batches and pushes sequentially
- Works with any framework
- Suitable for high-volume sensor writes merging with central backend on reconnect

### Storage Limits
- Chrome: up to 60% of total disk space per origin
- Firefox: 50% free disk, 20% per origin group
- Safari/iOS: ~500MB; 7-day cap unless PWA added to home screen
- **Plan for ~50MB minimum safe zone on mobile**

### Framework Comparison

| Stack | Offline DB | Sync | Strengths |
|-------|-----------|------|-----------|
| **React Native + WatermelonDB** | SQLite-backed, reactive | Built-in pull/push | Proven offline sync, 60fps lazy loading |
| **Flutter + Isar/Drift** | Isar (NoSQL), Drift (SQL) | Manual | Fast compile, single codebase |
| **Capacitor + RxDB/SQLite** | SQLite (encrypted) | RxDB replication | Web + native hybrid, reuse web devs |
| **Couchbase Lite + Capacitor** | Document DB | Built-in sync gateway | Enterprise-grade sync |

---

## 2. Cloud Platform Options

### AWS IoT Core / Greengrass (Recommended)

- **Greengrass v2:** Runs on edge devices with as little as 5MB RAM
- Deploys Lambda functions, ML models, Docker containers at edge
- Fleet management via MQTT with group-based deployments
- Operates autonomously when disconnected, syncs when restored
- **Edge Impulse integration** for TinyML model deployment
- Proven in disconnected/mission-critical environments

### Azure IoT Hub / IoT Edge
- IoT Edge runs containerized workloads (InfluxDB, Grafana) on edge devices
- TimescaleDB as Edge module for local time-series
- Strong Terraform integration
- Azure IoT Edge + InfluxDB + Grafana = documented reference architecture

### Google Cloud IoT
- **IoT Core shut down August 2023.** Not viable.
- Alternatives: EMQX, ThingsBoard (open-source), or AWS/Azure

### Time-Series Databases

| Database | Deployment | Strengths |
|----------|-----------|-----------|
| **AWS Timestream** | Serverless | Native AWS integration, auto-tiered storage |
| **InfluxDB** | Cloud, edge, self-hosted | Purpose-built TSDB, edge replication |
| **TimescaleDB** | PostgreSQL extension | Full SQL, runs on edge |

**Recommendation:** AWS Timestream for cloud (serverless, native IoT Core integration); InfluxDB for edge server (self-hosted, works offline).

---

## 3. Dashboard/Visualization

### Grafana (Industrial Standard)
- De facto for industrial IoT visualization; used by Siemens Insights Hub
- Native support for InfluxDB, TimescaleDB, Prometheus
- Proven for OEE monitoring, temperature, flow rates, equipment health
- CSS Electronics case study: Grafana + InfluxDB for CAN bus IoT data
- Can run on edge devices
- Open source with enterprise options

### Custom React Dashboard
- Maximum flexibility for mining-specific UX (equipment schematics, geo-spatial)
- Libraries: Recharts, D3.js, Deck.gl (geospatial)
- Higher dev cost but better offline-first integration
- Use when Grafana's plugin model is insufficient

### Low-Code (Retool, Appsmith)
- Retool: strongest for internal admin tools
- Appsmith: open-source, self-hostable
- Neither has strong offline-first or real-time streaming
- Best suited for back-office admin, not field mobile apps

**Recommendation:** Grafana embedded in web dashboard for deep analytics; custom React components in mobile app for field UX.

---

## 4. Data Security and Compliance

### Key Standards
- **IEC 62443:** Primary standard for industrial automation security (IT/OT)
- **NIST SP 800-82:** Guide to ICS security
- **ISO 27001:** Information security management

### Mining-Specific Risks
- IoT devices with default credentials, lack encryption, limited patching
- IT/OT convergence expands attack surface
- SCADA/OT network exposure, telemetry interception, remote equipment control

### Recommendations
- **At rest:** SQLCipher (AES-256) for local SQLite on mobile
- **In transit:** TLS 1.3 for all API calls; MQTT over TLS for sensor data
- **Device auth:** Certificate-based (AWS IoT X.509, Azure DPS)
- **Network:** Separate OT (equipment telemetry) from IT (dashboard/admin)
- **Audit:** Event-sourced trails for compliance

---

## 5. Connectivity at Remote Mining Sites

| Technology | Bandwidth | Latency | Monthly Cost | Best For |
|-----------|-----------|---------|-------------|----------|
| **Starlink (LEO)** | 100-400+ Mbps | 20-40ms | ~$250 | Primary site connectivity |
| **GEO VSAT** | 2-50 Mbps | 600ms+ | $500-2,000 | Safety-critical, guaranteed SLA |
| **Private LTE/5G** | 100+ Mbps | <20ms | High CAPEX | On-site mesh, autonomous vehicles |
| **Mesh Wi-Fi** | Variable | Low | Low | Camp/facility coverage |

**Key:** Starlink has transformed mining connectivity (25-50ms latency vs 600ms+ GEO). But intermittent outages occur — **offline-first is a hard requirement, not optional.**

---

## 6. Successful Offline Industrial Apps

### Caterpillar MineStar
- Fleet, Terrain, Detection, Health, Command modules
- Edge processing on vehicles for autonomous operation during connectivity gaps
- 200M+ autonomous miles, 9.1B+ tons moved

### Field Service Platforms
- **IFS Cloud:** Full asset lifecycle, predictive maintenance, offline
- **Alpha TransForm:** Cross-platform with offline mobile data capture
- **ReachOut Suite / FieldBoss:** Work orders + parts tracking offline with sync-on-reconnect

### Common Architecture Pattern
All successful mining apps: **local-first data capture and processing on device, background sync when connected.** Paper-based fallback eliminated by ensuring app never requires connectivity for core functions.

---

## 7. Edge Computing for ML

### TinyML for Mining (ESN-PdM Framework)

| Inference Location | Accuracy | Latency | Power Savings |
|-------------------|----------|---------|---------------|
| **On-sensor (TinyML)** | 90%+ | 3.33ms | 44% reduction, 104 hrs operation |
| **On-gateway (edge)** | 90%+ | 146.67ms | Moderate |
| **Cloud** | 99% | 641.71ms | N/A |

### Frameworks
- **TensorFlow Lite for Microcontrollers:** Most widely adopted TinyML
- **Edge Impulse + AWS Greengrass:** Integrated deployment pipeline
- **NVIDIA Jetson:** Perception stack for autonomous mining equipment

### Recommended Architecture
1. **Tier 1 (On-sensor):** TinyML on nRF52840 for anomaly detection (<5ms, ultra-low power)
2. **Tier 2 (On-gateway):** TFLite on ESP32-S3 for multi-sensor fusion, failure classification
3. **Tier 3 (Site edge):** Full models on edge server for fleet-wide patterns
4. **Tier 4 (Cloud):** Historical analytics, model training, cross-site benchmarking

---

## 8. Recommended Tech Stack for FilterIQ

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| **Mobile frontend** | React + Capacitor | Web + native hybrid, BLE access, deploy as PWA too |
| **Offline DB** | RxDB + SQLite (SQLCipher) | Encrypted local storage, proven sync |
| **Visualization** | Grafana (web) + Recharts (mobile) | Industrial standard + custom mobile UX |
| **Cloud IoT** | AWS IoT Core + Greengrass | Edge autonomy, native MQTT, fleet OTA |
| **Time-series** | AWS Timestream (cloud) + InfluxDB (edge) | Serverless cloud + offline-capable edge |
| **Edge ML** | TFLite Micro (gateway) + TinyML (sensors) | Sub-200ms inference without connectivity |
| **Connectivity** | Starlink primary + VSAT failover | App designed to function fully offline |
| **Security** | IEC 62443 aligned, SQLCipher, mTLS, X.509 | Industrial grade |
