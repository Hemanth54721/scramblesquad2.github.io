# GHOST PAPER — Exam Control Panel & Examination Portal (v2)

[![Live Website Preview](https://img.shields.io/badge/Live%20Preview-GitHub%20Pages-0F4CFE?style=for-the-badge&logo=github)](https://hemanth54721.github.io/-scramblesquad/)
[![Deploy Python Backend on Render](https://img.shields.io/badge/Deploy%20Python%20SQLite-Render-059669?style=for-the-badge&logo=render)](https://render.com/deploy?repo=https://github.com/Hemanth54721/-scramblesquad)

> **Live Interactive Website Preview (GitHub Pages):** https://hemanth54721.github.io/-scramblesquad/

A zero-dependency, SQLite-backed examination security ecosystem (**Exam Control Panel** & **Examination Portal**) built for **VertechX 14 (GHOST PAPER)** with a clean white-and-royal-blue floating-card dashboard, **All 500 Examination Centres Directory** (Row Cards + 500 Grid Matrix + Show All 500), **Visible Question-by-Question Leak Sandbox**, **Admin Paper Assignment & Dispatch**, **Counter-Leak Replacement**, **3-of-4 IST SHA-256 Trustee Quorum**, **3-Member Centre Portal Gate**, and **Strict 3-Hour Student Examination Portal**.

---

## Key Features

| Module | Implementation |
| :--- | :--- |
| **All 500 Examination Centres Directory** | Browse all `CENTRE-001` to `CENTRE-500` (400 Online + 100 Offline 20%) via Row Cards or 500 Grid Matrix, instant search, status filters, and `25 / 50 / 100 / Show All 500` paging |
| **3,000-Q Bank & 500 Equal-Difficulty Papers** | 10 topics x 300 questions, 40 setters x 75 items; 90 Qs/paper across 9 equal difficulty bands (`0.00` avg parity, max 6 per setter), stored in SQLite (`ghost_paper.db`) |
| **Visible Leak-Tracing Sandbox** | Creates `sandbox_runs/SBX-*/`, iterates **each leaked question 1-by-1** across all 500 centres (`500 -> ~20 -> 1`), pinpoints the leaked centre, and automatically assigns a **0%-overlap** replacement paper |
| **Admin Portal: Assign & Send Papers** | Assigns current or brand-new 0%-overlap papers to any of the 500 centres (or bulk-sends all 500), logs to `dispatch_log`, exports `.txt` files, and generates `<=200-byte` signed offline QRs |
| **Security System** | **3-of-4 Trustee Quorum** (`Gagan`, `Aditya`, `Rizwan`, `Hemanth` via `Name + IST Time` SHA-256, max 3 attempts) + **3-Member Centre Gate** (`ck7007`, `ks9009`, `ui1080`) + **3-Hour IST GitHub Portal Monitor** |
| **Student Examination Portal** | `Name` + `Name + Any Number` login (e.g. `Rahul` / `Rahul101`), strict 3-hour countdown lock, live reschedule banners, and interactive 90-question exam UI |

---

## Run Locally (Zero `pip install` Needed)

```bash
# 1. Full Web Application (http://127.0.0.1:5000)
python ghost_paper_app.py

# 2. Interactive SQLite Admin CLI
python ghost_paper_app.py --cli

# 3. 3-Member Gate + IST Login + 3-Hour GitHub Portal Monitor
python ghost_paper_app.py --portal
```

## Demo Credentials

* **Admin Trustees:** `Gagan`, `Aditya`, `Rizwan`, or `Hemanth` — Password = **`Name + Current IST 12h Time`** (live hint + Demo Auto-Fill built into the UI)
* **3-Member Centre Gate:** `ck7007`, `ks9009`, `ui1080` (all 3 distinct passcodes required)
* **Student Examination Portal:** Any name (e.g., `Rahul`) — Password = **`Name + Any Number`** (e.g., `Rahul101`)
