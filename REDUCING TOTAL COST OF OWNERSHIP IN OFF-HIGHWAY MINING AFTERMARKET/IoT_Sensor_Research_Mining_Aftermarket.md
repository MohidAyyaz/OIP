# IoT Sensor Technologies & Connectivity for Mining Aftermarket
## Research Report — Avoiding NB-IoT SIM Costs

---

## 1. Low-Cost Sensor Options for Filter & Equipment Condition Monitoring

### 1.1 Differential Pressure Sensors (Filter Clogging Detection)

| Product / Component | Type | Key Specs | Approx. Cost |
|---|---|---|---|
| **Eaton VS6** | Electronic DP sensor for hydraulic/lube filters | IP67, up to 420 bar (6,000 psi), 4-20mA output, cold-start suppression, M12 LED connector ("traffic light" status), compatible with most Eaton filter housings | Est. $80-150 (OEM volume) |
| **Ellenex PDT2** | Ultra-low-range DP transmitter | ±125 Pa / ±500 Pa ranges, integrated temp sensor, LPWAN-ready (LoRaWAN, NB-IoT, Cat-M1), battery-powered | ~$150-250 retail |
| **Honeywell ABPD / ABP2** | Board-mount MEMS DP sensor | ±60 Pa to ±10 kPa, SPI/I2C digital output, very low cost at chip level | $5-15 per chip (volume) |
| **Sensirion SDP800 series** | MEMS-based digital DP | ±500 Pa, I2C, excellent for air filter monitoring, low drift | $10-25 per chip |
| **Banner DX80 wireless DP** | Wireless industrial DP sensor | 900 MHz, battery-powered, IP67 | ~$300-500 |

**Key insight:** At chip level, MEMS differential pressure sensors cost $5-25. A complete wireless BLE sensor node with DP sensing, MCU, antenna, and enclosure can be built for **$25-60 in BOM at volume (1,000+ units)**.

### 1.2 Vibration Sensors (MEMS Accelerometers)

| Component | Specs | Cost |
|---|---|---|
| **Analog Devices ADXL1002** | Single-axis, ±50g, 11 kHz BW, ideal for condition monitoring | ~$15-25 |
| **Analog Devices ADXL355/ADXL356** | 3-axis, low noise, up to ±40g | ~$10-20 |
| **STMicroelectronics IIS3DWB** | 3-axis, wide bandwidth vibration-specific, up to 6.3 kHz | ~$8-15 |
| **STMicroelectronics ISM330DHCX** | 6-axis IMU with machine learning core, edge processing | ~$5-10 |
| **Bosch BMA400** | Ultra-low-power 3-axis, 0.85 uA, good for always-on monitoring | ~$2-4 |

**Key insight:** MEMS accelerometers are mature, high-volume components. The ADXL1002 + SPH0641LU (ultrasonic MEMS mic) combination has been validated in published research as a **low-cost condition monitoring pair with BLE raw data + LoRa processed feature transmission**.

### 1.3 Sound/Acoustic Sensors (Anomaly Detection)

| Component | Specs | Cost |
|---|---|---|
| **Knowles SPH0641LU** | Ultrasonic MEMS mic, up to 80 kHz, digital PDM output | ~$2-4 |
| **STMicro IMP23ABSU** | Ultrasonic MEMS mic up to 80 kHz, 120 uA, predictive maintenance focused | ~$3-5 |
| **Nisshinbo NM2101** | Acoustic sensor specifically designed for predictive maintenance, anomaly detection | ~$5-10 |
| **InvenSense ICS-43434** | Low-noise digital MEMS mic, I2S output | ~$2-3 |

**Key insight:** Ultrasonic MEMS microphones detect faults in the >20 kHz spectrum **much earlier** than vibration analysis (0-10 kHz). Combined vibration + acoustic sensing on one node provides superior early fault detection. Edge ML on low-power MCUs (STM32, nRF52) enables on-device anomaly classification, reducing data transmission needs.

### 1.4 Temperature Sensors

| Component | Specs | Cost |
|---|---|---|
| **Sensirion SHTC3** | Temp + humidity, I2C, ±0.2°C accuracy | ~$2-3 |
| **TI TMP117** | ±0.1°C accuracy, I2C, ultra-low power | ~$2-4 |
| **Maxim DS18B20** | 1-Wire, -55 to +125°C, stainless steel probe versions | ~$1-3 |
| **NTC Thermistors** | Cheapest option, analog, wide range | ~$0.10-0.50 |

**Essentially commodity-priced.** Often integrated into multi-sensor nodes at negligible incremental cost.

### 1.5 Flow Sensors

| Product | Specs | Cost |
|---|---|---|
| **Sensirion SLF3x** | Liquid flow, inline, digital | ~$30-50 |
| **Gems FT-110** | Turbine-type, rugged, analog | ~$50-150 |
| **ifm SM-series** | Magnetic-inductive, IP67/IP69K, CAN/IO-Link | ~$200-500 |
| **Ultrasonic clamp-on** | Non-invasive, no contact with fluid | ~$100-400 |

**Note:** Flow sensors are more expensive than other sensor types and harder to miniaturize. For filter monitoring, **differential pressure is a more cost-effective proxy** for flow restriction than direct flow measurement.

### 1.6 Particle Counters (Oil/Fluid Contamination)

| Product | Technology | Output | Cost |
|---|---|---|---|
| **ifm LDP100** | Laser light-blockage, ISO 4406 / SAE AS4059E | CAN bus, 4-20mA, switching | ~$1,800-2,000 |
| **MP Filtri ICM 2.0** | Laser particle counting, inline | WiFi, CAN, RS232 | ~$1,500-2,500 |
| **Parker iCountPD** | Laser, permanent mount | RS232, 4-20mA, CAN (J1939) | ~$1,500-2,500 |
| **Hydac CSM series** | Laser contamination sensor | CAN, analog | ~$1,000-2,000 |
| **Low-cost turbidity approach** | IR LED + photodiode turbidity measurement (proxy for contamination) | Analog/I2C | ~$5-20 chip level |

**Key insight:** True laser particle counters are expensive ($1,000-2,500). A **cost-effective alternative** is using turbidity sensors or simple optical absorption measurements as a contamination trend indicator, combined with periodic lab analysis. This reduces per-node cost from ~$2,000 to ~$20-50.

---

## 2. Cost-Effective Wireless Connectivity (Avoiding NB-IoT SIM Cards)

### 2.1 Connectivity Comparison Matrix

| Technology | Range | Data Rate | Power | Per-Node Cost | Recurring Cost | Best For |
|---|---|---|---|---|---|---|
| **BLE 5.x** | 10-100m | 2 Mbps | Very low (uA sleep) | $1-3 chip | **$0** | Sensor-to-gateway on same vehicle |
| **LoRa/LoRaWAN** | 2-15 km | 0.3-50 kbps | Low | $3-10 module | **$0** (private) | Vehicle-to-base station |
| **Zigbee/Thread** | 10-100m (mesh extends) | 250 kbps | Low | $2-5 chip | **$0** | Mesh between sensors on vehicle |
| **Wi-Fi HaLow (802.11ah)** | 1-3 km | 150 kbps-86 Mbps | Moderate | $5-15 module | **$0** | Intermediate range, IP-native |
| **NB-IoT** | Cellular range | 250 kbps | Moderate | $5-10 module | **$1-5/mo SIM** | Avoid — adds recurring cost |
| **CAN bus (J1939)** | Wired, on-vehicle | 250-500 kbps | N/A (wired) | $2-5 transceiver | **$0** | Leveraging existing vehicle wiring |

### 2.2 BLE to Gateway Approach (RECOMMENDED PRIMARY)

**Architecture:** Multiple BLE sensor nodes on a single vehicle --> 1 BLE gateway per vehicle --> Cellular/LoRa uplink

**Advantages:**
- BLE chips (nRF52840, ESP32-C3) cost $1-3
- Zero recurring connectivity cost per sensor
- BLE 5.x supports Long Range mode (coded PHY): up to 400m LOS
- Ultra-low power: sensors can run years on coin cell
- Well-suited for on-vehicle distances (typically <20m between sensor and gateway)
- Mature ecosystem, OTA firmware updates possible

**Products:**
- Nordic nRF52840 ($3-5 in volume) — best-in-class BLE SoC
- ESP32-C3 ($1.50-3) — lowest cost, Wi-Fi + BLE combo
- Dialog DA14695 ($2-4) — ultra-low power BLE

### 2.3 LoRa/LoRaWAN for Long-Range

**Architecture:** Vehicle gateway with LoRa radio --> Mine-site LoRaWAN base station --> Cloud

**Advantages:**
- No SIM, no cellular subscription
- 2-15 km range in open mine environments
- Private network, full control
- Sub-GHz frequency penetrates dust, terrain better
- Gateway can serve entire mine fleet

**Products:**
- Semtech SX1262 LoRa module ($3-8)
- RAK WisGate Edge Pro (outdoor IP67 gateway): $372
- RAK WisGate Edge Lite 2 (indoor): $139
- Heltec LoRa 32 dev boards: $15-25
- TEKTELIC Kona Micro gateway: ~$300-500

**Deployment:** 2-4 LoRaWAN gateways can cover an entire open-pit mine site. Total infrastructure cost: $1,000-2,000 for site-wide coverage with zero recurring fees.

### 2.4 Zigbee/Thread Mesh Networks

**On-vehicle mesh:** Sensors form a self-healing mesh network across the vehicle body.

- Range: 10-100m per hop, mesh extends coverage
- Thread is IP-native (6LoWPAN), easier cloud integration
- Chips: Silicon Labs EFR32 ($3-5), Nordic nRF52840 supports Thread
- **Drawback:** More complex than BLE star topology for small sensor counts per vehicle
- **Best for:** Vehicles with 10+ sensors where BLE gateway range is challenged

### 2.5 Wi-Fi HaLow (802.11ah)

- Sub-1 GHz (900 MHz band), up to 3 km range
- IP-native (standard Wi-Fi stack)
- A single HaLow AP can serve thousands of devices
- **Still emerging** — fewer ruggedized products available vs LoRa
- Gateway: AsiaRF HaLow gateway ~$150-250
- **Best for:** Future consideration as ecosystem matures

### 2.6 CAN Bus / J1939 as Data Backbone (HIGH VALUE)

**Concept:** Tap into existing vehicle CAN bus to read OEM sensor data (engine temp, oil pressure, RPM, hours) AND add aftermarket sensors that report via CAN, with one cellular gateway per vehicle.

**Key products:**
- CSS Electronics CANedge2: J1939 data logger with WiFi/LTE, ~$400-600
- InHand VT320: Rugged Cat M1 LTE gateway with J1939/CAN, GPS — ~$200-400
- iWave Telematics Gateway: J1939 + cellular + WiFi + BLE
- Amplified.com.au CAN-to-MQTT gateway

**Advantages:**
- Leverages existing wiring and OEM sensors already installed
- Single cellular SIM per vehicle (not per sensor)
- J1939 provides engine hours, coolant temp, oil pressure, intake restriction, DTC codes — much of this data is already available
- Aftermarket sensors with CAN output (e.g., Eaton VS6) plug directly in

**This is the single most cost-effective approach for vehicles that already have J1939.** One gateway + SIM replaces dozens of individual NB-IoT SIMs.

---

## 3. Recommended Gateway/Hub Architecture

### Per-Vehicle Architecture

```
[BLE Sensor] ──┐
[BLE Sensor] ──┤
[BLE Sensor] ──┼──> [Vehicle Gateway] ──> [LoRaWAN Base Station] ──> Cloud
[BLE Sensor] ──┤    (BLE + CAN + LoRa     OR
[CAN Bus]   ───┘     + optional LTE)     [Cellular Direct]
```

### Vehicle Gateway Specifications
- **MCU:** nRF52840 or ESP32-S3 (BLE + processing)
- **Long-range radio:** SX1262 LoRa module OR LTE Cat-M1 modem
- **CAN interface:** MCP2515 or built-in (for J1939)
- **GPS:** u-blox NEO-M8 or similar
- **Power:** Vehicle 12V/24V with DC-DC converter
- **Enclosure:** IP67 minimum
- **Storage:** Local SD card for store-and-forward when out of coverage
- **Estimated BOM:** $50-100 at volume
- **Commercial equivalent:** InHand VT320 (~$200-400), CSS Electronics CANedge2 (~$400-600)

### Mine-Site Infrastructure
- 2-4 LoRaWAN gateways (RAK WisGate Edge Pro @ $372 each) on high points
- LoRaWAN Network Server: The Things Stack (free for <10 gateways, or self-hosted)
- Edge server or direct cloud forwarding via MQTT
- **Total site infrastructure: $1,500-3,000** (one-time, no recurring)

---

## 4. Power Options for Mining Environment Sensors

### 4.1 Battery Power

| Battery Type | Capacity | Estimated Life (BLE sensor, 1 min intervals) | Notes |
|---|---|---|---|
| CR2032 coin cell | 230 mAh | 6-12 months | Cheapest, easy replacement |
| CR123A lithium | 1,500 mAh | 2-4 years | Common in industrial sensors |
| AA Lithium (Energizer L91) | 3,000 mAh | 3-5 years | Widely available |
| ER34615 (D-cell lithium thionyl) | 19,000 mAh | 5-10 years | Best for set-and-forget |
| Li-SOCl2 3.6V | 2,400-19,000 mAh | 5-10 years | Industrial standard, -40 to +85°C |

### 4.2 Vehicle Power Tap

- Mining vehicles run 12V or 24V DC systems
- DC-DC buck converter (24V to 3.3V/5V) costs $1-3
- **Best for gateway devices** that need continuous power and cellular/LoRa radio
- Requires wiring harness connection — adds installation labor
- Consider cigarette lighter / Deutsch connector for easy install

### 4.3 Energy Harvesting

| Source | Power Output | Feasibility in Mining |
|---|---|---|
| **Vibration (electromagnetic)** | 1-30 mW @ 0.1-1g | HIGH — mining equipment vibrates continuously during operation |
| **Vibration (piezoelectric)** | 0.1-5 mW | MODERATE — lower output but simpler |
| **Solar (small panel)** | 10-100 mW | LOW — dust accumulation, shaded areas on equipment |
| **Thermoelectric (TEG)** | 1-10 mW | MODERATE — engine/exhaust heat differentials available |
| **RF harvesting** | <1 mW | LOW — insufficient for continuous operation |

**ReVibe Energy** makes commercial vibration energy harvesters for industrial sensors that can power BLE sensor nodes indefinitely on vibrating screens and rotating equipment (9-25 Hz range optimal).

### 4.4 Recommended Approach

- **Sensors on vehicle body:** Lithium battery (3-5 year life) with BLE, replaceable during scheduled maintenance
- **Vehicle gateway:** Hardwired to vehicle 24V power
- **Sensors on vibrating equipment (screens, crushers):** Vibration energy harvesting
- **Remote/inaccessible sensors:** Li-SOCl2 D-cell for 5-10 year life

---

## 5. Ruggedization Requirements for Mining

### 5.1 Environmental Standards

| Parameter | Minimum Requirement | Recommended |
|---|---|---|
| **Ingress Protection** | IP67 (dust-tight, 1m immersion) | IP69K (high-pressure washdown) |
| **Operating Temperature** | -20°C to +70°C | -40°C to +85°C |
| **Vibration** | IEC 60068-2-6 (10-150 Hz, 2g) | MIL-STD-810G (up to 20g) |
| **Shock** | IEC 60068-2-27 (15g, 11ms) | MIL-STD-810G (40g) |
| **EMC** | EN 61000-6-2 (industrial immunity) | — |
| **Dust** | IP6X (complete dust protection) | Critical in mining |
| **UV Resistance** | UV-stabilized enclosure | Required for outdoor mounting |
| **Chemical Resistance** | Resistant to diesel, hydraulic oil, coolant | Common exposure in mining |

### 5.2 Enclosure Materials

- **Stainless steel 316L:** Best corrosion resistance, expensive, used for sensors in direct fluid contact
- **Die-cast aluminum:** Good strength-to-weight, common for gateways, ~$5-15
- **Glass-filled nylon (PA66-GF30):** Low cost, good chemical resistance, common for sensor housings, ~$2-5
- **Potted/overmolded electronics:** Completely sealed PCB in epoxy or polyurethane, excellent vibration resistance

### 5.3 Mounting Considerations

- Vibration isolation mounts for sensitive electronics
- Magnetic mount options for easy repositioning
- M12/M8 connectors standard for industrial sensors (IP67 rated)
- Deutsch DT/DTM connectors standard for vehicle/heavy equipment
- Cable strain relief essential

---

## 6. Existing Mining IoT Sensor Products & Platforms

### 6.1 MANN+HUMMEL Senzit

- **Function:** Air filter condition monitoring (differential pressure) + engine hours + GPS location + trip history
- **Connectivity:** 4G LTE cellular (per-device SIM)
- **Price:** ~$180 retail (Senzit HDA100)
- **Subscription:** Required for cloud platform access
- **Status:** "No longer accepting new customers" (as of recent reports) — opportunity for alternative/successor
- **Key lesson:** Senzit proves the market for filter monitoring. Its reliance on per-device cellular SIM is exactly the cost problem to solve.

### 6.2 Caterpillar MineStar / Product Link

- **Product Link Elite (PLE):** Factory-installed telematics gateway, cellular connectivity
- **MineStar Edge:** Cloud platform (subscription SaaS)
- **Coverage:** Fleet management, health monitoring, GPS, productivity
- **Limitation:** Proprietary, Cat-equipment-only, expensive subscription
- **Opportunity:** Aftermarket solution works across all OEM brands

### 6.3 Other Commercial Solutions

| Company | Product | Focus | Connectivity |
|---|---|---|---|
| **Komatsu KOMTRAX** | OEM telematics | Fleet/health monitoring | Cellular (OEM-locked) |
| **Hitachi ConSite** | OEM telematics | Fleet monitoring | Cellular (OEM-locked) |
| **Teletrac Navman** | Aftermarket telematics | Fleet tracking + J1939 | Cellular gateway |
| **Geotab** | GO9 device | Fleet/J1939 data | Cellular + BLE beacons |
| **TRACTIAN** | Vibration/acoustic sensors | Predictive maintenance | WiFi/cellular |
| **Banlaw** | Fuel management sensors | Fuel/fluid monitoring | Wired + gateway |
| **Schroeder Industries** | Fluid condition monitoring | Particle counting, moisture | CAN bus |
| **Donaldson** | iCue filter monitoring | Air filter restriction | Cellular |
| **Parker iCountPD** | Inline particle monitor | Oil contamination | CAN J1939, RS232 |

### 6.4 Open-Source / Dev Platforms

- **RAK WisBlock:** Modular LoRaWAN sensor platform, mix-and-match sensor boards, ~$30-100 per node
- **Heltec LoRa 32:** ESP32 + LoRa dev board, $15-25
- **LilyGo T-Beam:** ESP32 + LoRa + GPS, ~$20-30
- **Arduino MKR WAN 1310:** LoRaWAN-ready, ~$35
- **Low-Cost LoRa Gateway (open-source):** Raspberry Pi + SX1276 concentrator, <$100

---

## 7. Cost Analysis

### 7.1 Per Sensor Node Cost (BLE, at volume 1,000+ units)

| Component | Cost |
|---|---|
| MCU + BLE (nRF52832 or ESP32-C3) | $1.50-3.00 |
| Differential pressure MEMS sensor | $5-15 |
| MEMS accelerometer (ADXL355 or ISM330DHCX) | $5-10 |
| Temperature sensor | $1-2 |
| PCB + passives | $2-5 |
| Antenna (chip or PCB trace) | $0.20-1.00 |
| Battery holder + CR123A | $2-4 |
| Enclosure (IP67 plastic) | $3-8 |
| Assembly + test | $3-5 |
| **Total BOM per multi-sensor node** | **$23-53** |

### 7.2 Per Vehicle Gateway Cost

| Component | Cost |
|---|---|
| MCU (ESP32-S3 or similar) | $3-5 |
| BLE radio (integrated in MCU) | $0 |
| LoRa module (SX1262) | $5-8 |
| OR LTE Cat-M1 modem (Quectel BG96) | $10-20 |
| CAN transceiver (MCP2562) | $1-2 |
| GPS module (u-blox) | $8-15 |
| DC-DC converter (24V to 3.3V) | $2-3 |
| PCB + passives + antenna | $5-10 |
| Enclosure (IP67 aluminum) | $10-20 |
| Assembly + test | $5-10 |
| **Total gateway BOM** | **$49-93** |

### 7.3 Commercial Product Pricing (for comparison)

| Item | Cost |
|---|---|
| Senzit HDA100 (filter monitor) | ~$180 |
| RAK Sensor Hub (LoRaWAN sensor node) | $99-129 |
| RAK WisGate Edge Pro (LoRaWAN gateway) | $372 |
| RAK WisGate Edge Lite 2 (indoor gateway) | $139 |
| InHand VT320 (vehicle telematics gateway) | ~$200-400 |
| CSS Electronics CANedge2 (J1939 logger + WiFi/LTE) | ~$400-600 |
| ifm LDP100 (oil particle counter) | ~$1,800-2,000 |
| Eaton VS6 (DP filter sensor, no wireless) | ~$80-150 est. |
| Geotab GO9 (fleet telematics) | ~$100-150 + subscription |

### 7.4 Total System Cost Estimate (Per Vehicle)

**Scenario: 5 BLE sensors + 1 gateway per vehicle, 50-vehicle fleet**

| Item | Qty | Unit Cost | Total |
|---|---|---|---|
| BLE multi-sensor nodes (custom) | 5 | $40 | $200 |
| Vehicle gateway (custom) | 1 | $75 | $75 |
| LoRaWAN base station gateways | 3 (site-wide) | $400 | $1,200 |
| Installation labor per vehicle | 1 | $100 | $100 |
| Cloud platform (self-hosted or TTN) | — | — | $0-500/yr |
| **Per-vehicle cost** | | | **$375 + $24 share of base stations** |
| **Per-vehicle total** | | | **~$399** |
| **50-vehicle fleet total** | | | **~$20,000 + $1,200 infrastructure** |

**Versus NB-IoT approach (5 sensors per vehicle, each with SIM):**
- 250 SIM cards x $3/month = $750/month = **$9,000/year recurring**
- Sensor hardware with cellular: 250 x $100 = $25,000
- No gateway needed, but massive recurring cost

**Savings with BLE+LoRa approach: ~$9,000/year recurring costs eliminated**

---

## 8. Recommended Architecture Summary

### Optimal Stack

1. **Sensor layer:** Custom BLE 5.x sensor nodes with nRF52840, combining DP sensor + accelerometer + temperature + MEMS mic. IP67 enclosure, CR123A battery (3+ year life). BOM: ~$35-50/node.

2. **Vehicle backbone:** Tap J1939 CAN bus for OEM sensor data (free data — engine hours, coolant temp, oil pressure, intake restriction). One CAN-to-BLE bridge if needed.

3. **Vehicle gateway:** BLE collector + LoRa uplink (or LTE Cat-M1 where cellular available). Powered by vehicle 24V. Stores data locally, forwards when in range. One SIM per vehicle maximum (or zero with LoRa).

4. **Site infrastructure:** 2-4 LoRaWAN gateways on high points (headframes, maintenance buildings). Private LoRaWAN network. Total: ~$1,200-2,000.

5. **Cloud/edge:** MQTT broker, time-series database (InfluxDB/TimescaleDB), analytics dashboard. Self-hosted or lightweight cloud (AWS IoT Core at $1/million messages).

### Key Design Principles
- **No SIM per sensor** — BLE to vehicle gateway, single uplink per vehicle
- **Leverage J1939** — 50%+ of useful data already flows on the CAN bus
- **Edge processing** — ML anomaly detection on sensor node, transmit alerts not raw data
- **Store-and-forward** — mining vehicles go in/out of coverage; gateway buffers data
- **OEM-agnostic** — works on Cat, Komatsu, Hitachi, Liebherr, any J1939 vehicle

---

## Sources

- [Eaton VS6 Electronic Differential Pressure Sensor](https://www.eaton.com/us/en-us/company/news-insights/news-releases/2024/New-vs6-electronic-differential-pressure-sensor-expands-eatons-range-of-clogging-indicators.html)
- [Ellenex PDT2 Differential Pressure Sensor](https://www.ellenex.com/post/top-20-applications-of-differential-pressure-sensor)
- [Low-cost MEMS Accelerometer and Microphone Condition Monitoring Sensor (ScienceDirect)](https://www.sciencedirect.com/science/article/pii/S2468067224000191)
- [Analog Devices — Intro to MEMS Vibration Monitoring](https://www.analog.com/en/resources/analog-dialogue/articles/intro-to-mems-vibration-monitoring.html)
- [STMicroelectronics Predictive Maintenance Sensors](https://www.st.com/content/dam/sat-2022/documents/st-predictive-maintenance-with-st-sensors.pdf)
- [Nisshinbo NM2101 Acoustic Sensor for Predictive Maintenance](https://www.nisshinbo-microdevices.co.jp/en/products/featured-products/nm2101.html)
- [MANN+HUMMEL Senzit Platform](https://www.mann-hummel.com/en/areas-of-expertise/product-brands/senzit/)
- [Senzit HDA100 Pricing](https://www.fleetfilter.com/mm5/graphics/00000002/Senzit%20HDA100%20Air%20Filter%20Monitor.pdf)
- [NB-IoT vs LoRaWAN Comparison](https://www.iotforall.com/nb-iot-vs-lorawan-which-to-use-for-industrial-iot-applications)
- [LoRaWAN vs NB-IoT (MOKO Smart)](https://www.mokosmart.com/lorawan-vs-nb-iot-how-do-they-compare-and-differ/)
- [RAK Wireless WisGate Gateway Store](https://store.rakwireless.com/collections/wisgate-lorawan-gateways)
- [RAK WisBlock Sensor Platform](https://store.rakwireless.com/collections/wisblock-sensor)
- [CSS Electronics J1939 Data Logger](https://www.csselectronics.com/pages/j1939-data-logger-wifi-telematics-fleet-management)
- [InHand VT320 Vehicle Telematics Gateway](https://westwardsales.com/inhand-ivt320-gateway)
- [Bluetooth-to-J1939 Gateways (JCOM1939)](https://jcom1939.com/bluetooth-to-j1939-gateways-in-fleet-management-telematics-eld-compliance-and-iot-integration/)
- [ReVibe Energy — Vibration Energy Harvesting](https://revibeenergy.com/energy-harvesting/)
- [Wi-Fi HaLow 802.11ah Overview](https://www.cavliwireless.com/blog/nerdiest-of-things/understanding-wifi-halow-and-its-connectivity-benefits)
- [IP Ratings for Mining (Neousys)](https://www.neousys-tech.com/edge-ai-computing/knowledge/choosing-ip66-ip67-and-ip69k-ratings.html)
- [Caterpillar MineStar Solutions](https://www.cat.com/en_US/by-industry/mining/minestar-solutions.html)
- [ifm LDP100 Oil Particle Counter](https://www.ifm.com/us/en/category/200_020_050_020)
- [MP Filtri ICM 2.0 Contamination Monitor](https://www.mpfiltri.com/product/in-line-contamination-monitors/)
- [Parker iCountPD Inline Particle Monitor](https://www.hydradynellc.com/product/ipd12225210/inline-particle-monitor-icountpd)
- [Low-Cost LoRa Gateway (Open Source)](https://github.com/CongducPham/LowCostLoRaGw)
- [Sensor Technology for Mining (E&MJ)](https://www.e-mj.com/features/sensor-technology-spawns-new-iot-solutions-for-mining/)
- [TRACTIAN Condition Monitoring in Mining](https://tractian.com/en/blog/mining-condition-monitoring)
- [IoT in Mining Guide (Appinventiv)](https://appinventiv.com/blog/iot-in-mining-industry/)
