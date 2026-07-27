# Sankat Mitra 🆘

**"आपका संकट, हमारा साथ" — Your crisis, our companion.**

Sankat Mitra is an autonomous ground robotics platform built for **post-disaster search, rescue, and situational awareness**. Deployed in environments too hazardous or inaccessible for first responders — collapsed structures, gas-prone rubble, smoke-filled zones — it provides real-time environmental sensing, hazard detection, and remote navigation to assist rescue teams in the critical hours after a disaster.

![Sankat Mitra Rover — Prototype Build](./sankat_mitra_rover.jpeg)
*Current prototype chassis — tracked drive base with onboard sensor and driver stack.*

---

## 🎯 Mission

In the aftermath of disasters (earthquakes, building collapses, industrial accidents), first responders face two major risks before they can safely enter a site: **toxic/combustible gas exposure** and **unknown structural terrain**. Sankat Mitra acts as a scout — going in first, sensing hazards, and relaying data back to a safe control point so human responders know what they're walking into.

---

## 🧠 Core Capabilities

- ⚠️ **Gas & Smoke Hazard Detection** — flags combustible gas leaks and smoke/air-quality hazards in real time
- 🌡️ **Environmental Monitoring** — tracks ambient temperature and humidity at the disaster site
- 📍 **GPS-Tagged Telemetry** — logs and streams location data for mapping safe/unsafe zones
- 🕹️ **Remote-Controlled Tracked Navigation** — traverses rubble and confined spaces via dual motor-driven tracks
- 🔋 **Onboard Power Management** — Li-ion powered with dedicated regulation for sensor and drive electronics

---

## 🛠️ Hardware & Sensor Stack

| Component | Function |
|---|---|
| **MQ2 Gas Sensor** | Detects combustible/flammable gases — LPG, smoke, propane, methane |
| **MQ9 Gas Sensor** | Detects carbon monoxide (CO) and other combustible gases — critical for post-fire/collapse zones |
| **DHT11** | Ambient temperature & humidity sensing for site condition monitoring |
| **NEO-6M GPS Module** | Real-time location tracking and geotagging of sensor readings |
| **BTS7960 Motor Driver(s)** | High-current dual H-bridge driver controlling the tracked drive motors |
| Li-ion Battery Pack | Primary onboard power source |
| Tracked Chassis | Rubble/uneven-terrain traversal |

*(Hardware stack is under active iteration — see Status below.)*

---

## 💻 Software Stack

- Embedded C++ (Arduino/ESP32) — sensor polling, motor control, GPS parsing
- Python — ground-station processing, data logging, telemetry dashboard *(planned)*
- Serial/WiFi telemetry link between rover and ground control station

---

## 📌 Status

🚧 **Active development / prototyping phase**
- ✅ Chassis and tracked drive assembled
- ✅ BTS7960 motor driver integrated
- ✅ Sensor wiring (MQ2, MQ9, DHT11, NEO-6M) in progress
- ⏳ Ground control dashboard — pending
- ⏳ Enclosure & wiring cleanup — pending

---

## 📄 License

*(Add license here)*
