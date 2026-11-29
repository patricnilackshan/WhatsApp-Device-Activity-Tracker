<div align="center">

# Device Activity Tracker

A proof-of-concept that infers WhatsApp and Signal device activity by measuring the round-trip time of silent delivery receipts.

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)

</div>

> **Disclaimer:** Proof-of-concept for educational and security-research purposes only. It demonstrates a real privacy vulnerability in WhatsApp and Signal. See the full disclaimer below.

## Overview

This project implements the attack described in the paper *"Careless Whisper: Exploiting Silent Delivery Receipts to Monitor Users on Mobile Instant Messengers"* (Gegenhuber et al., University of Vienna & SBA Research). By sending silent probe messages and measuring the Round-Trip Time (RTT) until a client acknowledgement is received, the tool infers whether a target device is actively in use or idle — a side channel that leaks activity patterns over time and demonstrates a significant messaging-app privacy weakness.

**What it detects:**
- When a device is actively in use (low RTT) vs. standby/idle (higher RTT)
- Potential network changes (e.g. mobile data vs. WiFi)
- Activity patterns over time

## Example

![Device Activity Tracker Interface](example.png)

The web interface shows real-time RTT measurements, device-state detection, and activity patterns.

## Features

- RTT-based activity detection for both WhatsApp and Signal
- Two probe methods: **Delete** (default) and **Reaction**, both targeting a non-existent message ID
- Dynamic threshold (90% of the median RTT) that adapts to network conditions
- Web dashboard (React) plus a CLI mode (WhatsApp only)
- Dockerized deployment via `docker compose`

## Tech Stack

| Layer | Technology |
|-------|------------|
| Backend | Node.js 20+, TypeScript, Express, Socket.IO |
| WhatsApp integration | @whiskeysockets/baileys |
| Frontend | React, Tailwind CSS |
| Deployment | Docker, docker compose, Nginx |

## Getting Started

### Prerequisites
- Node.js 20+ and npm
- A WhatsApp account (for the WhatsApp tracker)
- Docker (optional, for the containerized workflow)

### Installation
```bash
git clone https://github.com/patricnilackshan/WhatsApp-Device-Activity-Tracker.git
cd WhatsApp-Device-Activity-Tracker
npm install
cd client && npm install && cd ..
```

### Run with Docker (recommended)
```bash
cp .env.example .env     # optionally customize ports
docker compose up --build
```
- Frontend: http://localhost:3000 (or your `CLIENT_PORT`)
- Backend: http://localhost:3001 (or your `BACKEND_PORT`)

Stop with `docker compose down`.

### Manual setup
```bash
npm run start:server   # Terminal 1 — backend
npm run start:client   # Terminal 2 — frontend
```
Open http://localhost:3000, scan the QR code with WhatsApp, then enter the phone number to track.

### CLI mode (WhatsApp only)
```bash
npm start
```

### Configuration

| Variable | Purpose |
|----------|---------|
| `BACKEND_PORT` | Backend server port (default 3001) |
| `CLIENT_PORT` | Frontend port (default 3000) |
| `SIGNAL_API_URL` | URL of the Signal API server (for Signal tracking) |
| `BACKEND_URL` | Backend base URL used by the client |
| `NODE_ENV` | Node environment |

## Usage

Example CLI output:
```
╔════════════════════════════════════════════════════════════════╗
║ Device Status Update - 09:41:51                                ║
╠════════════════════════════════════════════════════════════════╣
║ Status:     Standby                                            ║
║ RTT:        1104ms   Avg(3): 1161ms   Median: 1195ms          ║
║ Threshold:  1075ms                                            ║
╚════════════════════════════════════════════════════════════════╝
```
- **Online:** actively used (RTT below threshold)
- **Standby:** idle/locked (RTT above threshold)
- **Offline:** unreachable (no client ACK received)

## How It Works

See [`docs/HOW_IT_WORKS.md`](docs/HOW_IT_WORKS.md) for the full technical explanation.

The tracker sends a probe (a delete request or a reaction to a non-existent message ID) and measures the time until the CLIENT ACK (Status 3) returns. That interval is the RTT. A dynamic threshold — 90% of the median of recorded RTTs — classifies each measurement as active or standby, and the median is continuously updated to adapt to network conditions.

## Project Structure

```
WhatsApp-Device-Activity-Tracker/
├── src/
│   ├── tracker.ts         # WhatsApp RTT analysis
│   ├── signal-tracker.ts  # Signal RTT analysis
│   ├── server.ts          # Backend API (both platforms)
│   ├── index.ts           # CLI interface
│   └── scripts/
│       └── init-signal.ts # Starts the signal-cli REST API container
├── client/                # React web interface (own Dockerfile + nginx.conf)
├── docs/HOW_IT_WORKS.md   # Deeper technical explanation
├── example.png            # UI screenshot
├── Dockerfile             # Backend image
├── docker-compose.yml
├── package.json
├── tsconfig.json
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## How to Protect Yourself

The most effective mitigation is enabling **Settings → Privacy → Advanced → "Block unknown account messages"** in WhatsApp, which limits an attacker's ability to spam probes from unknown numbers. Disabling read receipts helps with regular messages but does **not** stop this attack. As documented by the original authors, the vulnerability remained exploitable in WhatsApp and Signal at the time of writing.

## Disclaimer

For educational and security-research purposes only. Never track anyone without their explicit consent — doing so may violate privacy laws. Authentication data (`auth_info_baileys/`) is stored locally and must never be committed to version control. Use responsibly.

## My Contributions

This fork extends the upstream project with:

- **Accurate multi-device counting** (`src/tracker.ts`): the upstream tracker double-counted a phone that appears under both its phone-number JID and its LID, and missed linked companion devices that never reply. Metrics are now de-duplicated by device index, so both identities of the same device collapse into one entry while real companions stay separate.
- **Device labelling in the UI** (`client/src/components/ContactCard.tsx`): devices are shown as *Phone* (index 0) or *Linked device* (index ≥ 1). Also fixed a type error in the Recharts tooltip `labelFormatter`.
- **Technical write-up** ([`docs/HOW_IT_WORKS.md`](docs/HOW_IT_WORKS.md)): a guide to probes, RTT measurement, device counting, WhatsApp transport and stanzas, Noise vs Signal protocol layers, and the pairing flow.

## Credits

This repository is a fork of [gommzystudio/device-activity-tracker](https://github.com/gommzystudio/device-activity-tracker), built on [@whiskeysockets/baileys](https://github.com/WhiskeySockets/Baileys). The underlying technique is based on research by Gegenhuber et al.:

```bibtex
@inproceedings{gegenhuber2024careless,
  title={Careless Whisper: Exploiting Silent Delivery Receipts to Monitor Users on Mobile Instant Messengers},
  author={Gegenhuber, Gabriel K. and G{\"u}nther, Maximilian and Maier, Markus and Judmayer, Aljosha and Holzbauer, Florian and Frenzel, Philipp {\'E}. and Ullrich, Johanna},
  year={2024},
  organization={University of Vienna, SBA Research}
}
```

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for details.

## Author

**Patric Nilackshan** — [GitHub](https://github.com/patricnilackshan) · [LinkedIn](https://linkedin.com/in/patricnilackshan)
