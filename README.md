<div align="center">
  <img src="src/assets/logo.svg" alt="RedSentinel original logo" width="240" />

  # RedSentinel

  ### See the Threat. Understand the Risk. Defend with Intelligence.

  **A defensive threat-intelligence and security-operations platform** for exploring telemetry, explaining detections, correlating alerts, and guiding analyst-led incident triage.

  <p>
    <a href="https://github.com/saravanavel07/Red-Sentinel-ThreatIntelligence"><img alt="Project" src="https://img.shields.io/badge/Project-RedSentinel-FF334F?style=for-the-badge&logo=github&logoColor=white"></a>
    <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-Frontend-3178C6?style=for-the-badge&logo=typescript&logoColor=white"></a>
    <a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-UI-61DAFB?style=for-the-badge&logo=react&logoColor=black"></a>
    <a href="https://www.python.org/"><img alt="Python" src="https://img.shields.io/badge/Python-Services-3776AB?style=for-the-badge&logo=python&logoColor=white"></a>
    <a href="https://vite.dev/"><img alt="Vite" src="https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white"></a>
  </p>

  <img src="docs/particle-network.svg" alt="Animated RedSentinel threat-intelligence particle network" width="100%" />
</div>

---

## ✨ Overview

RedSentinel brings defensive security workflows into an analyst-friendly interface. It combines a **React and TypeScript SOC dashboard** with a **Python service layout** for event ingestion, explainable detections, incident handling, and optional AI-assisted triage.

> **Demo note:** The dashboard starts with sample data and includes scenario simulations that generate synthetic events. Its moving particle network is an ambient visual effect—not a live network sensor. A production live deployment needs an authorized telemetry source and configured backend integration.

## 🛡️ What it does

- Explore events, alerts, incidents, and threat-intelligence context in a SOC-style dashboard.
- Review explainable detections and the evidence behind flagged events.
- Correlate related alerts into incidents with severity, risk score, status, and analyst notes.
- Simulate defensive scenarios using generated records.
- Review optional AI-assisted triage summaries and recommendations; analysts remain responsible for validating findings.
- Enjoy an animated particle-network background in the app, with a reduced-motion setting.

## 🌌 Live particle motion

The **live animated particle network runs in the web application** using the existing canvas component. It creates ambient motion behind the dashboard and responds to the app's reduced-motion setting. GitHub README pages do not execute the application's JavaScript or canvas, so the animation is visible when you run the app—not as a moving canvas in this document.

- Animation component: [`src/components/ParticleNetworkCanvas.tsx`](src/components/ParticleNetworkCanvas.tsx)
- Original logo: [`src/assets/logo.svg`](src/assets/logo.svg)

## 🧭 Architecture

```mermaid
flowchart LR
    Sources[Authorized telemetry sources] --> Ingest[Python ingestion service]
    Ingest --> Normalize[Validation and normalization]
    Normalize --> Detect[Explainable detection and risk scoring]
    Detect --> Correlate[Alert correlation and incident records]
    Correlate --> Triage[Optional AI-assisted triage]
    Triage --> Review[Human analyst review]
    Detect --> UI[React and TypeScript dashboard]
    Correlate --> UI
    Review --> UI
```

The repository contains a frontend at the root and a Python platform under `RedSentinel/`. The frontend includes sample data and client-side scenario simulation; backend services must be configured and connected for end-to-end telemetry workflows.

## 🧰 Technology stack

| Area | Technologies |
|---|---|
| Web interface | React 19, TypeScript, Vite, Tailwind CSS v4 |
| UI and motion | Motion, Lucide React, custom particle canvas |
| Python services | Django, Django REST Framework, Flask, Pydantic |
| AI-assisted triage | LangGraph, LangChain Core, Google GenAI/Gemini integration |
| Data layer | Django ORM; SQLite/PostgreSQL are described in the Python platform documentation |

<div align="center">
  <a href="https://react.dev/"><img alt="React" height="82" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg"></a>&nbsp;&nbsp;
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" height="82" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg"></a>&nbsp;&nbsp;
  <a href="https://vite.dev/"><img alt="Vite" height="82" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vitejs/vitejs-original.svg"></a>&nbsp;&nbsp;
  <a href="https://www.python.org/"><img alt="Python" height="82" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg"></a>&nbsp;&nbsp;
  <a href="https://www.djangoproject.com/"><img alt="Django" height="82" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/django/django-plain.svg"></a>&nbsp;&nbsp;
  <a href="https://flask.palletsprojects.com/"><img alt="Flask" height="82" src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/flask/flask-original.svg"></a>
</div>

## 🚀 Getting started

### Frontend

**Prerequisites:** Node.js and npm.

```bash
git clone https://github.com/saravanavel07/Red-Sentinel-ThreatIntelligence.git
cd Red-Sentinel-ThreatIntelligence
npm install
npm run dev
```

Open the local URL printed by Vite. The development server is configured to use port `3000`.

```bash
npm run lint   # TypeScript type check
npm run build  # Production frontend build
npm run preview
```

### Python platform

The Python project is in `RedSentinel/`. Create and activate a virtual environment, then install its dependencies:

```bash
cd RedSentinel
python -m venv .venv

# macOS/Linux
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

Configure the environment variables required by the Django, ingestion, and optional AI integrations in your local environment. Keep credentials out of source control. From `RedSentinel/`, run the documented service commands:

```bash
python manage.py migrate
python manage.py runserver
```

In another terminal, start the ingestion service:

```bash
cd RedSentinel
python ingestion_service/app.py
```

The Python services and frontend are separate components. Configure their endpoints, credentials, CORS, and data flow before expecting end-to-end live events.

## 🧪 Validation

```bash
# From the repository root
npm run lint
npm run build

# From RedSentinel/
python -m unittest discover tests
```

## 🔐 Security and responsible use

- Use this defensive project only with systems and data you are authorized to monitor.
- Treat simulated events as synthetic demonstrations, not indicators of an active incident.
- AI output can be incomplete or incorrect; verify every claim against telemetry and require analyst review.
- Store secrets outside the repository and secure any deployed ingestion endpoints.
- Review privacy, retention, access control, and audit requirements before connecting production data.

## 📄 License

A license file is present under [`RedSentinel/`](RedSentinel/LICENSE). Review its terms before redistributing or reusing the project. The license file applies according to its stated scope.

---

<div align="center">
  <strong>RedSentinel — See the Threat. Understand the Risk. Defend with Intelligence.</strong>
</div>
