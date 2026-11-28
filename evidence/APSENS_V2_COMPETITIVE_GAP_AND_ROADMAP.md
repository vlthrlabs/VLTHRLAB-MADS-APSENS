# APSENS v2 Competitive Gap Analysis & Open-Source Expansion Plan

**Status:** Planned Post-Viability Engineering Roadmap (Unlocked After Field Viability Pilot)  
**Machine-Readable Companion:** [`APSENS_V2_COMPETITIVE_GAP_AND_ROADMAP.json`](./APSENS_V2_COMPETITIVE_GAP_AND_ROADMAP.json)

---

## 1. What Global Incumbents Do That APSENS v1/v5 Does Not Yet Do

Global enterprise suites (**Bently Nevada System 1**, **SKF Enlight**, **Emerson AMS**, **Siemens Senseye**, and **Augury**) win industrial contracts through five operational capabilities beyond core anomaly detection:

1. **Live 24/7 SCADA/PLC Polling:** Pulling live tags over OPC-UA, Modbus TCP, and MQTT Sparkplug B so engineers never manually export CSV files.
2. **Automated CMMS Work-Order Creation:** Pushing alerts directly into SAP PM, IBM Maximo, or mobile messaging so a warning immediately becomes an assigned technician ticket.
3. **Exact Bearing Geometry Pinpointing:** Using bearing catalogs to label exact failure frequencies (**BPFO** outer race, **BPFI** inner race, **BSF** ball spin, **FTF** cage).
4. **Multi-Site Fleet Dashboards & Role-Based Access:** Unified portals across multiple plants with Operator, Reliability Manager, and Executive views.
5. **Commercial Trust Infrastructure:** Certified **ISO 18436 human vibration analyst** second-opinion backing (SKF), outcome-backed service packages (Augury), and local system-integrator reseller channels (Senseye).

---

## 2. Full APSENS v2 Open-Source Additions Plan

APSENS v2 closes these gaps using proven, open-source Python and industrial tools while keeping **zero cloud lock-in**, **zero PLC write authority**, and **low local cost**:

### V2 Addition 1: Bearing Fault Frequency (BPFO / BPFI / BSF / FTF) Catalog Pinpointer
- **Target Module:** `engine/v2_bearing_fault_pinpointer.py` + `models/bearing_geometry_catalog.json`
- **How It Works:** Adds an open bearing-geometry lookup table (common SKF/FAG/Timken industrial series: `6200`, `6300`, `22200`, `NU`/`NJ`) and a pure-`scipy` harmonic peak matcher on top of our existing `v5_signal_physics.py` Hilbert envelope spectrum.
- **Value Delivered:** Upgrades alerts from *"High envelope kurtosis"* to *"Outer Race Fault (BPFO 3.58x shaft speed) detected on Drive-End Bearing 6205"*.
- **Zero New Dependencies:** 100% pure Python/NumPy/SciPy (WDAC-safe).

### V2 Addition 2: CMMS, Email & WhatsApp Webhook Dispatcher
- **Target Module:** `engine/v2_webhook_dispatcher.py`
- **How It Works:** Pure-Python HMAC-SHA256 signed webhook engine with retry/dead-letter logging plus ready-made **n8n** and REST payload templates for **SAP PM**, **IBM Maximo**, **Odoo Maintenance**, **OpenMAINT**, **Email (SMTP)**, **Microsoft Teams**, and **WhatsApp Business API**.
- **Value Delivered:** Automatically routes verified `FAULT_ALERT` and `SENSOR_FAULT` cards to the exact maintenance queue or shift supervisor without manual report forwarding.

### V2 Addition 3: Read-Only OPC-UA & Modbus TCP Poller (+ Optional MQTT Sparkplug B)
- **Target Module:** `engine/v2_opcua_modbus_poller.py`
- **Open-Source Stack:** Python **`asyncua`** (OPC-UA client), **`pymodbus`** (Modbus TCP client), and optional **`paho-mqtt`** (Sparkplug B payload subscriber).
- **Strict Security Rule:** Strictly read-only (`get_value` and `read_holding_registers` only). Zero PLC write or trip commands exist anywhere in code, keeping OT cybersecurity sign-off fast.

### V2 Addition 4: Multi-Site On-Premise Fleet Dashboard Pack
- **Open-Source Stack:** **DuckDB / TimescaleDB + Grafana** dashboards reading APSENS JSON/Parquet outputs on the local plant LAN (Operator, Reliability Manager, and Executive views with zero mandatory cloud upload).

### V2 Addition 5: Commercial Trust & Human-in-the-Loop Layer
- Partner with 1 to 2 local Nigerian **ISO 18436 certified vibration analysts** to provide human second-opinion sign-off on critical alerts during early plant rollouts.
- Package a white-label **"Bring Your Last Failure" Replay Kit** for local oil-servicing and power-maintenance channel partners.

---

## 3. Deliberate Non-Goals (What We Will NOT Copy)
- **Hardwired API 670 Millisecond Trip Relays:** APSENS will remain read-only advisory software and will never replace hardware safety shutdown systems like Bently Nevada 3500.
- **Proprietary Locked Sensor Hardware:** APSENS will remain sensor-agnostic and compatible with standard industrial accelerometers and existing SCADA historians.
