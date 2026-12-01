# RiskVista — Financial Risk Intelligence Platform

**Project:** Zetheta Algorithms Private Limited — Project 1A (Adaptive Dashboard Design System: Real-Time Risk Monitoring)  
**Deliverable:** Responsive interactive UI prototype and design handoff package  
**Status:** Demonstration prototype; synthetic data only.

## Run locally

Requirements: Node.js 18+ and npm.

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. To create a production build:

```bash
npm run build
npm run preview
```

## Features

- Executive risk overview with KPI cards, risk trend, severity distribution and priority alerts.
- Simulated live transaction monitoring.
- Searchable and filterable risk alert register.
- Alert investigation modal with overview, activity and notes tabs.
- Editable assignment and case status controls.
- Transaction register with CSV export.
- Customer risk profile cards.
- Risk analytics and category breakdown.
- Investigation case management view.
- Report generation and CSV download.
- Settings and profile preferences screen.
- Responsive desktop, tablet and mobile layouts.

## Important prototype limitations

This is a front-end demonstration. It does not connect to a bank, payment network, transaction stream, identity provider, AML service or fraud-detection engine. All names, customer profiles, amounts, alert records, risk scores and events are synthetic examples. Live indicators represent a simulated interface state only. Do not use the prototype to make financial, compliance or customer decisions.

The UI/UX assignment is described as confidential and the work is stated to remain the property of Zetheta Algorithms Private Limited. Keep the repository private, use only authorized collaborators, and follow the company's ownership-transfer and submission instructions. Do not publish this project or its screenshots without written authorization.

## Suggested Figma handoff

Create a private Figma file and use the following pages:

1. `00 — Cover & Documentation`
2. `01 — Research & Discovery`
3. `02 — User Flows`
4. `03 — Wireframes`
5. `04 — Design System`
6. `05 — Desktop UI`
7. `06 — Tablet UI`
8. `07 — Mobile UI`
9. `08 — Interactive Prototype`
10. `09 — Usability Testing`
11. `10 — Final Handoff`

Suggested frames: Desktop 1440px, Tablet 1024px, Mobile 390px. These are design reference widths, not device limitations.

## Design tokens

- Background: `#0B0F19`
- Primary surface: `#111827`
- Secondary surface: `#151E2D`
- Border: `#263244`
- Primary accent: `#9A83FF`
- Critical: `#F16B78`
- High: `#F5A65B`
- Medium: `#8B7CF6`
- Low / positive: `#35C7A2`
- Typography: Manrope (headings), DM Sans (interface text)

## Prototype workflows

1. Overview → Risk Alerts → Alert detail → Assign analyst → Update status → Save.
2. Live Monitoring → Search transaction → Open related alert.
3. Customer Risk → Review synthetic customer risk profile.
4. Risk Analytics → Change reporting period → Review trends.
5. Reports → Select report template → Export CSV.
