<div align="center">

# 🛡️ ShipProof
### **Continuous Checkout Protection & Instant Recovery**

> **Customer experience & checkout verification — powered by live browser journeys.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-shipproof--cd48.onrender.com-10b981?style=for-the-badge&logo=render)](https://shipproof-cd48.onrender.com/)
[![Next.js](https://img.shields.io/badge/Frontend-Next.js%2016%20%2B%20React%2019-000000?style=for-the-badge&logo=nextdotjs)](frontend/)
[![FastAPI](https://img.shields.io/badge/Backend-FastAPI%20%2B%20Python%203.12-009688?style=for-the-badge&logo=fastapi)](backend/)
[![Kane CLI](https://img.shields.io/badge/Verification-Kane%20CLI-6366f1?style=for-the-badge)](https://www.npmjs.com/package/@testmuai/kane-cli)

[Live Site](https://shipproof-cd48.onrender.com/) • [Demo Store](https://shipproof-cd48.onrender.com/store) • [Visual Showcase](#-visual-showcase) • [3-Step Walkthrough](#-3-step-interactive-walkthrough) • [Architecture](#-closed-loop-architecture) • [Quickstart](#-quickstart-guide)

</div>

---

## 📸 Visual Showcase

### 1. Store Verification Dashboard (Healthy State)
*Real-time KPIs (`Orders Checked`, `Protected Revenue`, `Sales at Risk`, `Issues Auto-Fixed`), Store Health & Testing controls, Resolution Studio, and an embedded live browser preview with 7-step Customer Journey Progress.*

![ShipProof Store Verification Dashboard](docs/images/console_healthy.png)

<br/>

### 2. Automated Defect Detection & Resolution Studio
*When a checkout defect is detected (`Checkout Broken`), ShipProof pinpoints the failing step (`Proceed to Checkout` — 5/7 steps), surfaces `Problem Detected` vs. `Staged Solution`, and stages a 1-click fix in Resolution Studio.*

![ShipProof Defect Detection and Resolution Studio](docs/images/console_defect_detection.png)

<br/>

### 3. Acme Voyager Demo Storefront (`/store`)
*Built-in target e-commerce storefront (**Acme Voyager — Springlight Performance Gear**) featuring product catalog, variant selection, shopping bag, and express checkout.*

![Acme Voyager Store Catalog](docs/images/store_catalog.png)

<br/>

### 4. Simulated Checkout Defect & Express Checkout Recovery
*Left/Top: Injected checkout defect disabling the `Proceed to Checkout` button on `/cart`. Right/Bottom: Restored Express Checkout flow on `/checkout`.*

| Simulated Checkout Defect (`/cart`) | Restored Express Checkout (`/checkout`) |
| :---: | :---: |
| ![Shopping Bag with Defect](docs/images/store_cart_defect.png) | ![Restored Express Checkout](docs/images/store_checkout.png) |

---

## ⚡ What ShipProof Does

Modern e-commerce deployments move fast, and silent regressions in critical customer paths—like a disabled checkout button, broken cart subtotal, or unresponsive variant selector—can cost revenue before anyone notices.

**ShipProof** continuously runs real browser-based customer journeys against your storefront, monitors checkout health on an automated schedule (`1 min`, `2 min`, or `5 min`), quantifies **Sales at Risk**, and orchestrates end-to-end **Diagnosis → Fix Review → Live Re-Test → Recovery** in one unified dashboard.

### Key Capabilities
- **Continuous Store Monitoring**: Scheduled shopper probes (`1m`, `2m`, `5m`) with live countdown and instant manual `Check Store Now` / `Run Customer Order Test` triggers.
- **Custom Journey Prompt Bar & Quick Checks**: Run targeted checks via natural-language prompts or 1-click presets:
  - `Verify Checkout Flow`
  - `Verify Cart & Prices`
  - `Verify Product Options`
  - `Browse Store Catalog`
  - `Simulate Defect → Quick Fix`
- **7-Step Live Customer Journey Verification**:
  1. `Open Store` — Load Acme storefront
  2. `Browse Products` — Find Voyager Shoes
  3. `Select Product Options` — Choose Size M (`$99.00`)
  4. `Add to Bag` — Trigger cart addition
  5. `Verify Cart` — Confirm subtotal (`$99.00`)
  6. `Proceed to Checkout` — Navigate to Secure Checkout
  7. `Verify Purchase` — Confirm order placement
- **Resolution Studio (6-Step Pipeline)**: `Issue Spotted` → `Diagnosis` → `Solution` → `Review Fix` → `Re-Test Store` → `Store Protected!`, with `Apply Fix & Verify Store` and `View Fix Details`.
- **Embedded Live Store Preview**: Inspect the live `/store` inside the dashboard with URL bar, reload, and `Open Tab` controls.

---

## 🏆 3-Step Interactive Walkthrough

You can test the full detection-and-recovery loop directly on the live site at **[shipproof-cd48.onrender.com](https://shipproof-cd48.onrender.com/)**:

| Step | Action | What Happens |
| :---: | :--- | :--- |
| **`1`** | **`1 Simulate Store Defect`** | Toggles `defect_enabled: true` in the demo store's `config.json`. `Sales at Risk` flips to `Checkout Broken` and disables the `Proceed to Checkout` button on `/cart`. |
| **`2`** | **`2 Run Order Verification`** | Dispatches a live 7-step shopper probe (`POST /api/guard/probe`). Steps 1–5 pass, Step 6 (`Proceed to Checkout`) fails, and Resolution Studio transitions to `FIX READY FOR APPROVAL`. |
| **`3`** | **`3 Apply Instant Fix`** | Restores `defect_enabled: false`, re-enables checkout on `/cart`, increments `Issues Auto-Fixed`, and re-runs verification to confirm `7 of 7 verified (100%)`. |

---

## 🔄 Closed-Loop Architecture

```mermaid
sequenceDiagram
    autonumber
    actor User as Operator / User
    participant Console as ShipProof Dashboard (Next.js)
    participant API as FastAPI Backend (:8000)
    participant Kane as Kane CLI Browser Engine
    participant Store as Acme Voyager Store (:3005)

    User->>Console: 1. Clicks "1 Simulate Store Defect"
    Console->>API: POST /api/guard/defect
    API->>Store: Disables Checkout Button (config.json)
    User->>Console: 2. Clicks "2 Run Order Verification"
    Console->>API: POST /api/guard/probe
    API->>Kane: Launches Headless Browser Verification
    Kane->>Store: Executes 7-Step Customer Journey
    Store-->>Kane: Step 6 Blocked (Checkout Button Disabled)
    Kane-->>API: Streams NDJSON Events + Evidence Pack
    API-->>Console: Flags "Checkout Broken" & Stages Fix in Resolution Studio
    User->>Console: 3. Clicks "Apply Fix & Verify Store"
    Console->>API: Applies Patch & Triggers Live Re-Test
    API->>Store: Restores Checkout Button
    API->>Kane: Re-runs 7-Step Verification
    Kane-->>API: 7/7 Steps Passed
    API-->>Console: Updates Status to "ALL VERIFIED"
```

---

## 🛠️ Tech Stack

- **Frontend**: Next.js `16.4.6` (App Router), React `19.3.0`, Tailwind CSS v4, Motion, Lucide Icons, custom Springlight glassmorphic UI.
- **Backend API**: FastAPI `0.163.1`, Python 3.12, SQLAlchemy `2.1.8` (Async), SQLite (`aiosqlite`), Pydantic `2.14.3`, Uvicorn `0.54.0`.
- **Browser Verification Engine**: Kane CLI (`@testmuai/kane-cli`) running headless Chromium with NDJSON event streaming and `.evidence` archive generation.
- **Demo Target Store**: FastAPI + Jinja2 (`demo_targets/sample_store`) serving `/store`, `/product/{id}`, `/cart`, `/checkout`, and `/order-confirmation`.
- **Deployment**: Unified Docker container (`Dockerfile` + `render.yaml` + `scripts/start_production.sh`) running Next.js, FastAPI, Acme Store, and Kane CLI on Render.

---

## 💻 Quickstart Guide

### 1. Prerequisites
- **Node.js**: v20+ and `npm`
- **Python**: v3.11+
- **Kane CLI**: `@testmuai/kane-cli` (`npm install -g @testmuai/kane-cli`)

### 2. Local Development Startup
```bash
./scripts/demo.sh
```
Or start each service manually:
```bash
# Terminal 1: Acme Voyager Demo Store (:3005)
uvicorn demo_targets.sample_store.app:app --host 127.0.0.1 --port 3005

# Terminal 2: FastAPI Backend (:8000)
uvicorn backend.app.main:app --host 127.0.0.1 --port 8000

# Terminal 3: Next.js Frontend (:3000)
npm --prefix frontend run dev
```

### 3. Docker / Production Startup
The unified container in `Dockerfile` builds the Next.js frontend and launches all services via `scripts/start_production.sh`:
```bash
docker build -t shipproof .
docker run -p 10000:10000 shipproof
```

---

## 🗺️ Service Port Map

| Service | Local Port | Render Internal/Public | Description |
| :--- | :---: | :---: | :--- |
| **ShipProof Dashboard** | `3000` | `10000` (public `$PORT`) | Store Verification Console & Resolution Studio |
| **Acme Voyager Store** | `3005` | `3005` (proxied at `/store`) | Target e-commerce demo storefront |
| **FastAPI Backend** | `8000` | `8000` (proxied at `/api`) | Guard, runs, repairs, and health APIs |

---

## 📄 License

Distributed under the MIT License.
