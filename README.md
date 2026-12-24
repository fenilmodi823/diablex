# Diablex — Connected Continuous Glucose Monitoring (CGM) Prototype

[![React 19](https://img.shields.io/badge/React-19-61DAFB.svg)](https://react.dev/)
[![Express 5](https://img.shields.io/badge/Express-5-000000.svg)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-3-003B57.svg)](https://www.sqlite.org/)

A full-stack clinical dashboard prototype for real-time continuous glucose monitoring (CGM), combining live WebSocket telemetry ingestion, local SQLite time-series storage, patient/report views, and an interactive synthetic device bridge for testing meal, insulin, and exercise responses.

**Status:** Prototype (no public live deployment).  
**Credits:** Freelance prototype built in collaboration with **Shubham Modi** (Project Leader & Author, original concept) and **Fenil Modi**.

---

## Dashboard Preview

![Diablex Dashboard](docs/screenshot.png)

*Real-time glucose telemetry chart with 70–180 mg/dL target-zone visualization and clinical summary views.*

---

## Key Capabilities

- **Live Glucose Telemetry:** Real-time readings streamed from the Express backend to the React dashboard over **Socket.io**, plotted with interactive **Recharts** area/line views and target-range cues (`< 70 mg/dL` low, `70–180 mg/dL` target, `> 180 mg/dL` high).
- **Patient & Clinical Views:** Multi-page clinical interface (`Dashboard`, `Patients`, `PatientProfile`, `Trends`, `FollowUp`, `HealthReports`, `LabReports`, `Reports`, `Settings`) backed by REST routes (`/api/patients`, `/api/readings`, `/api/reports`, `/api/followups`).
- **SQLite Time-Series Persistence:** Local `diablex.db` database (`server/lib/db.js`) with indexed `patients`, `devices`, and `readings` tables (`patient_id`, `timestamp`, `device_id`, `seq`, `battery`, `mode`, `status`, `fw`).
- **Virtual CGM Sensor & Bridge Simulator:** Includes a Node.js bridge (`server/services/bridge.js`) supporting both serial hardware input (`serialport`) and an interactive `MOCK_MODE` physiological simulator (`MEAL`, `INSULIN`, `EXERCISE`, `SET`), plus a Python virtual sensor script (`firmware/diablex_sensor/main.py`).

---

## Verified Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend (`src/`)** | React 19, Vite 7, React Router 6, Tailwind CSS 4, Recharts, Lucide React, Socket.io Client |
| **Backend (`server/`)** | Node.js, Express 5, SQLite (`sqlite3`), Socket.io, SerialPort, dotenv |
| **Simulation & Firmware** | Node.js interactive mock/serial bridge (`server/services/bridge.js`), Python sensor script (`firmware/diablex_sensor/main.py`) |

---

## Repository Structure

```text
diablex/
├── src/                        # React 19 + Vite clinical dashboard
│   ├── components/             # GlucoseChart, WeeklyChart, MonthlyChart, DeviceSimulator, cards
│   ├── context/                # AuthContext
│   ├── hooks/                  # useGlucoseData, useSocket
│   ├── lib/                    # API client, deviceBus, seedData, utilities
│   └── pages/                  # Dashboard, Patients, PatientProfile, Trends, Reports, FollowUp
├── server/                     # Node.js + Express 5 + SQLite + Socket.io backend
│   ├── index.js                # HTTP + Socket.io entrypoint (default port 5050)
│   ├── lib/                    # db.js (SQLite schema/queries), socket.js
│   ├── routes/                 # patients, readings, reports, followups
│   └── services/               # bridge.js (serial / MOCK_MODE device simulator)
├── firmware/diablex_sensor/    # Virtual CGM sensor script (main.py)
├── docs/                       # Dashboard screenshot and Wokwi guide
└── RUN.md                      # Step-by-step local run guide
```

---

## Running Locally

**Prerequisites:** Node.js 18+ and npm.

### 1. Clone and install

```bash
git clone https://github.com/fenilmodi823/diablex.git
cd diablex
npm install
```

### 2. Start the backend API (Terminal 1)

Starts the Express server on `http://localhost:5050` and initializes `diablex.db`:

```bash
npm run server
```

### 3. Start the mock device bridge (Terminal 2)

Streams simulated `DX-SIM-001` glucose telemetry to the backend:

```powershell
# PowerShell
$env:MOCK_MODE="1"
node server/services/bridge.js
```

```bash
# macOS / Linux
MOCK_MODE=1 node server/services/bridge.js
```

Type interactive commands in the bridge terminal to test physiological responses:
- `MEAL 60` — simulate carbohydrate intake
- `INSULIN 2` — simulate insulin dose
- `EXERCISE 20` — simulate physical activity
- `SET 180` — set glucose directly (`HELP` lists all commands)

### 4. Start the web dashboard (Terminal 3)

```bash
npm run dev
```

Open **<http://localhost:5173>** in your browser.

---

## Notes & Known Artifacts

- The repository also contains early exploratory scaffolding (`apps/api`, `apps/mobile`, `docker-compose.yml`, `infra/compose.yml`) and unused packages (`mongoose` in `server/package.json`) from earlier architectural iterations; the active local prototype runs on the Express + SQLite + Vite stack documented above.
- See [RUN.md](RUN.md) and [CONTRIBUTING.md](CONTRIBUTING.md) for additional local notes.
