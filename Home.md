# Bambuzle Wiki

**Bambuzle** is a self-hosted monitoring dashboard for BambuLab 3D printers. It connects to BambuLab Cloud via MQTT, stores telemetry in SQLite, and serves a real-time web dashboard.

## Quick Links

- [[Release Notes]] — Changelog for all versions
- [GitHub Repository](https://github.com/sffoundry/bambuzle)

## Features

- Real-time printer status cards with temperature, progress, and fan data
- Historical temperature and progress charts (uPlot)
- Event log with sorting and filtering
- Configurable alert rules (state change, HMS error, temp anomaly, etc.)
- Multi-printer support via BambuLab Cloud device discovery
- H2D dual-nozzle support

## Getting Started

1. Clone the repo and run `npm install`
2. Copy `.env.example` to `.env` and fill in your BambuLab credentials
3. Run `npm start`
4. Open `http://localhost:3000`
