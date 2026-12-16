# EL9 — Free Online Electrical Control Panel CAD, 3-Line Wiring Diagram Generator & Motor/PLC Ladder Simulator

[![Live Web App](https://img.shields.io/badge/Web%20App-el9.kr-0A84FF?style=for-the-badge)](https://el9.kr/)
[![Panel CAD](https://img.shields.io/badge/Panel%20CAD-el9.kr%2Fpanel--cad-30D158?style=for-the-badge)](https://el9.kr/panel-cad)
[![Simulator](https://img.shields.io/badge/Ladder%20Simulator-el9.kr%2Fsimulator-FF9500?style=for-the-badge)](https://el9.kr/simulator)
[![30s Live Demo](https://img.shields.io/badge/YouTube-30s%20Live%20Demo-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtu.be/kLzLsNouISI)
[![Google Play](https://img.shields.io/badge/Google%20Play-EL9%20FIELD-414141?style=for-the-badge&logo=google-play&logoColor=white)](https://play.google.com/store/apps/details?id=com.el9field.app)
[![Korean](https://img.shields.io/badge/한국어-el9.kr%2Fko-6E7681?style=for-the-badge)](https://el9.kr/ko)

![EL9 Studio — Meeting Sheet, MindMap, Live Commissioning Panel, Backplate Layout & Wiring Audit](images/el9-studio-commissioning-workspace-en.png)

> *EL9 Studio all-in-one browser workspace: Project Meeting Sheet, MindMap-to-Ladder, Live Commissioning Panel, 1:1 Backplate Layout & Wiring Audit.*
>
> *"We’re sorry. We automate the schematics, layout, and live testing—you still have to wire the cabinet."*

**EL9** ([el9.kr](https://el9.kr/)) is a **free web-based electrical control panel design software and motor/PLC ladder simulator** that runs directly in your browser with **zero installation** and **no signup**.

Instead of drawing dumb lines on a blank 2D canvas, enter your 3-phase motor loads and control logic once — EL9 sizes breakers, contactors, overloads, cables, and conduits, and automatically generates synchronized **3-Line (Three-Line) Power Wiring Diagrams**, **Single-Line Diagrams (SLD)**, **Control Ladder Schematics**, **2D Backplate & Door Layouts**, **Nameplates**, **Terminal Block Schedules**, **BOM**, and **AutoCAD DXF / multi-sheet PDF** deliverables.

---

## Live Links
- **Motor Feeder & MCCB Sizing Calculator (EN):** https://el9.kr/
- **Panel CAD & 3-Line Diagram Overview (EN):** https://el9.kr/panel-cad
- **Control Panel & Motor Starter Simulator (EN):** https://el9.kr/simulator
- **EL9 Studio (Interactive Editor & Exporter):** https://el9.kr/ladder
- **30-Second Live Commissioning Demo (YouTube):** https://youtu.be/kLzLsNouISI
- **90-Second Forward/Reverse (F/R) Tutorial (YouTube):** https://youtu.be/aaSA8VJ1GZc
- **Official YouTube Channel:** https://www.youtube.com/@el9-kr
- **EL9 FIELD Offline Mobile Calculator (Google Play):** https://play.google.com/store/apps/details?id=com.el9field.app
- **한국어 메인 / 계산기 (KO):** https://el9.kr/ko

---

## Video Demos

| 90s Forward/Reverse (F/R) Motor Interlock Tutorial | 30s Live Commissioning & EOCR Trip Demo |
|---|---|
| [![90s Forward/Reverse Motor Interlock Tutorial](https://img.youtube.com/vi/aaSA8VJ1GZc/hqdefault.jpg)](https://youtu.be/aaSA8VJ1GZc) | [![30s Live Commissioning & EOCR Trip Demo](https://img.youtube.com/vi/kLzLsNouISI/hqdefault.jpg)](https://youtu.be/kLzLsNouISI) |

---

## Core Capabilities

### 1. Auto-Generate 3-Line (Three-Line) Wiring Diagrams & SLD from Motor Loads
- Enter 3-phase motor power (`kW` or `HP`), voltage, and starter type (**DOL**, **Reversing**, **Star-Delta / Y-Δ**, or **VFD**).
- Automatically computes Main & Branch **MCCB / ELCB / MPCB**, **Contactors (MC)**, **Overload Relays (TOR / EOCR)**, **power/ground/control cables**, and **conduit / tray sizes**.
- Automatically draws synchronized **3-line power wiring diagrams** and **Single-Line Diagrams (SLD)** with Main MCCB, SPD, ZCT, power factor capacitor (SC), CT/meters, motor branches, and control CP feeders.

### 2. Free Web-Based Electrical Control Panel & Motor Starter Simulator
- Build control logic visually using a **MindMap-to-Ladder** tree or direct ladder editing.
- Simulate **Direct-On-Line (DOL)** self-holding latches, **Forward/Reverse** interlocks, **Star-Delta (Y-Δ)** timer transitions, **EOCR** overload trip faults, and **PLC / Inverter Blackbox** I/O in real time.
- Switch between **Digital Logic Mode** and **Panel Commissioning Mode** (realistic relay pickup/dropout timing + clickable front-door pushbuttons, selector switches, E-Stop, and pilot lamps).
- Share live interactive circuits with field technicians, clients, or students via a one-click **URL / QR code**.

### 3. Synchronized 8-Sheet Control Panel Drawing Package
Every sheet shares a single live project model — no manual re-typing between schematics, panel layouts, and material lists:
1. **Cover & Drawing Index** (customizable Title Block Studio + DXF title block import)
2. **3-Line Power Wiring Diagram & Single-Line Diagram (SLD)**
3. **Control Ladder Schematic** (auto wire numbering & coil-to-contact cross-references)
4. **Internal 2D Backplate Layout Reference** (DIN rails, wiring ducts, breakers, contactors, terminals)
5. **Enclosure Front & Door Layout** (ø22/ø25/ø30 pushbuttons, lamps, meters, E-Stop, fans/louvers)
6. **Nameplate Schedule** (acrylic, SUS304, or aluminum legend plates)
7. **Terminal Block Schedule** (1-tier / 2-tier DIN terminal strips for main, motor, and field wiring)
8. **Bill of Materials (BOM)** (aggregated part numbers, ratings, socket bases, and quantities)

### 4. Multi-Standard Sizing & Open Export (DXF / PDF + Browser Restore)
- Export editable **AutoCAD DXF** drawings and **multi-sheet PDF** packages anytime.
- **Portable PDF Restore:** Any exported EL9 PDF can be re-opened directly in the browser to restore the full editable project, with offline/QR field viewing support.

---

## Screenshots

| 3-Line Power Schematic & SLD | Single-Line Diagram (SLD) |
|---|---|
| ![EL9 3-Line Power Schematic](images/el9-3phase-power-schematic-sld-en.png) | ![EL9 Single-Line Diagram](images/el9-single-line-diagram-en.png) |

| 2D Panel Backplate Studio | Real-Time Ladder Simulator |
|---|---|
| ![EL9 2D Panel Backplate Studio](images/el9-2d-panel-backplate-studio-en.png) | ![EL9 Ladder Logic Simulator](images/el9-ladder-logic-simulator-en.png) |

| Automated Terminal & Cable Schedule |
|---|
| ![EL9 Terminal and Cable Schedule](images/el9-terminal-cable-schedule-en.png) |

---

## Supported Electrical Standards

| Standard | Typical Voltage | Conductor Unit | Starter / Breaker Lineup |
|---|---|---|---|
| **NEC 430 (UL 508A)** | 480V / 208V (AC120V Ctrl) | AWG / kcmil (NEC 310.16) | 140M MPCB · 100-C Contactor · 592 OLR (HP) |
| **IEC 60364 (Europe)** | 400V / 230V (AC230V Ctrl) | mm² (IEC Cable) | 3RV Breaker · 3RT Contactor · 3RU OLR (kW) |
| **AS/NZS 3000 & 3008** | 400V / 415V (AC230V Ctrl) | mm² (AS/NZS 3008) | IEC/AU Motor Starter & Conduit Sizing |
| **KEC / KS (Korea)** | 380V / 220V / 440V (AC220V) | sq / mm² (CV Cable) | LS Electric MCCB · MC · TOR / EOCR (kW) |

---

## 한국어 요약
**EL9** ([el9.kr/ko](https://el9.kr/ko))는 별도 프로그램 설치 없이 웹 브라우저에서 바로 사용할 수 있는 **무료 온라인 전기 제어반 도면 작성 소프트웨어 및 래더 시뮬레이터**입니다.
- **모터 부하 입력 기반 3선도·단선도(SLD) 자동 생성:** 모터 용량(kW/HP), 전압, 기동방식(직입 DOL·정역·와이델타 Y-Δ·인버터)을 입력하면 KEC/IEC/NEC 기준 메인·분기 MCCB, MC, EOCR, 전선 굵기를 자동 산정하고 3선도(주회로 배선도), 단선도, 속판/도어 배치도, 명판, 단자대, BOM, AutoCAD DXF/PDF 도면을 한 번에 생성합니다.
- **무료 웹 전기 제어반·모터 기동·PLC 래더 시뮬레이터:** 직입기동(DOL), 정역 인터록, 와이델타(Y-Δ) 타이머, EOCR 트립, 도어 시운전 테스트를 실시간으로 검증하고 URL/QR 코드로 공유할 수 있습니다.
- 판넬 CAD 안내: https://el9.kr/ko/panel-cad · 래더 시뮬레이터 안내: https://el9.kr/ko/simulator

---

> *© 2026 EL9 ([el9.kr](https://el9.kr)). All rights reserved. Proprietary software; this repository contains public documentation, screenshots, and links only. Feedback & inquiries: `el9auto@gmail.com`.*
