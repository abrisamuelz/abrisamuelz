# Hi, I'm Sam 👋

**Systems architect & backend engineer: from the sensor on the wall to the platform in the cloud.**

I started in mechanical engineering (UTM) and worked as a technician before moving into software, so I build
systems that cover the whole path: field hardware → edge gateway → network → backend → dashboard. I design the
architecture, write the services (Go, Laravel, Python), set up the network and servers, and run them in production.

My systems monitor rail lines, rivers, radiation, hospital assets and building automation, where downtime and
bad data cost real money.

---

## 🧩 What I Can Do

**System architecture**
- Design multi-service platforms end to end: service boundaries, data flow, failure modes, build order
- Multi-tenant SaaS with SSO (OAuth2 / Passport), per-company data isolation and editions / billing
- High availability: active-passive failover, backups, watchdogs, resend-on-failure pipelines
- I write the blueprint before the code: architecture docs, API specs, phased plans

**Go engines & real-time services**
- Go IoT middleware with an admin API, WebSocket gateway, scheduler, workers and a watchdog
- SOAP / Modbus / MQTT protocol drivers for building-automation controllers
- Go WebSocket relays for real-time messaging, deployed per region
- Edge engines that buffer locally for weeks and sync large point counts upstream

**Backend & platforms**
- Laravel (11/12) and Python (FastAPI, Flask): REST APIs, queues, schedulers, state machines
- Ingest pipelines: dedupe, batch, validate and store high-frequency device data
- PostgreSQL, MySQL, Redis, InfluxDB time-series

**IoT, edge & hardware**
- PLC, Modbus RTU/TCP, RS485, MQTT, SOAP, RFID (Impinj), power meters
- ESP32 / Arduino firmware; designing a custom RK3568 Linux gateway (4G/5G, WiFi, LoRa failover, WireGuard)
- Node-RED and Telegraf for edge flows; Grafana dashboards

**Infrastructure & networking**
- Linux servers, Docker, Nginx, Cloudflare, DigitalOcean, GCP, Proxmox virtualization
- MikroTik / managed-switch networks for buildings: redundant RSTP cores, VLANs, IP planning
- CI/CD, maintenance and upgrade scripts, audits, secure remote access

**AI & automation**
- Self-hosted LLM stacks (Ollama, Open WebUI), AI agents and workflow automation (n8n)
- Daily AI-assisted development: orchestrating coding agents across projects

---

## 🏗️ Featured Work

| Project | Role & highlights |
|---|---|
| **AetherSync Engine** | Architected a Go IoT middleware for building-automation controllers: SOAP drivers, WebSocket gateway, scheduler, workers, watchdog; PostgreSQL + Redis + InfluxDB |
| **SSO Platform + Subsystems** *(ongoing)* | Laravel SSO hub with multi-tenancy and billing, plus connected apps: ticketing, CMMS/HRMS, timesheets, asset inventory, remote access, App Studio |
| **Self-hosted Remote Access** *(in progress)* | AnyDesk-style remote desktop + SSH gateway: host agents, WireGuard tunnels, encrypted vault with 2FA, full audit logs |
| **Hospital RFID Asset Tracking** | Impinj → MQTT → Node-RED → Laravel pipeline with RSSI dedupe, an asset state machine and loss detection |
| **Train Infrastructure Monitoring** *(ongoing)* | Real-time power, track and temperature monitoring for LRT/Monorail (Prasarana) |
| **Multi-site Energy Monitoring** | FastAPI + Telegraf + InfluxDB + Grafana across 15 remote sites with active-passive HA |
| **Custom Edge Gateway** *(designing)* | RK3568 Linux gateway: Modbus RTU/TCP → MQTT, multi-link failover, local buffering, Go edge engine |
| **Building Automation Networks** | MikroTik core/distribution design with RSTP redundancy for high-rise BMS |
| **River Monitoring Stations (MBSJ)** | PLC + Python sensor system, MQTT, CCTV uploads, custom audio siren |
| **Radiation Monitoring (ATOM)** | Firmware and backend for land and underwater radiation sensors nationwide |
| **e-Pelelong Selangor** | Integrated the state data exchange (SelGDX), e-Tanah, payment gateways and notifications |
| **Relay Chat Platform** *(architecture)* | Go WebSocket relay per region, Laravel control plane, Flutter app, ephemeral messages |

---

## 🧰 Tech Stack
- **Languages:** Go, PHP, Python, JavaScript, C/C++ (embedded)
- **Frameworks:** Laravel, FastAPI, Flask, Node.js, Vue.js, Flutter
- **Data:** PostgreSQL, MySQL, Redis, InfluxDB
- **Protocols:** MQTT, Modbus RTU/TCP, SOAP, REST, WebSocket, OAuth2
- **IoT / Edge:** ESP32, Raspberry Pi, RK3568, PLC, Impinj RFID, Node-RED, Telegraf
- **Infra:** Linux, Docker, Nginx, Proxmox, WireGuard, MikroTik, Cloudflare, DigitalOcean, GCP
- **Observability & automation:** Grafana, n8n, CI/CD
- **AI:** Ollama, Open WebUI, coding agents

---

## 🤝 Work With Me
Open to system architecture, IoT/edge integration, Go/Laravel backends and monitoring platforms.
🕘 Freelance and consulting on weeknights, **9 PM–12 AM (GMT+8)**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?logo=linkedin&logoColor=white)](https://linkedin.com/in/abrisam-zahari)

---

## 📊 GitHub Stats
![](https://github-readme-stats.vercel.app/api?username=abrisamuelz&theme=catppuccin_mocha&include_all_commits=true&count_private=true)
![](https://streak-stats.demolab.com/?user=abrisamuelz&theme=catppuccin_mocha)
![](https://github-readme-stats.vercel.app/api/top-langs/?username=abrisamuelz&theme=catppuccin_mocha&layout=compact)
