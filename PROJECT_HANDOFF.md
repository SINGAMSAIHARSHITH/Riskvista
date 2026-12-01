# Project 1A — UX & Product Handoff

## Product concept
RiskVista is a proposed financial risk intelligence dashboard for financial institution risk analysts, risk managers and compliance officers. It centralizes risk signals, transaction context, alert queues and investigation workflows.

## Problem statement
Financial institutions may receive large volumes of transactions, risk events and operational alerts from multiple systems. Fragmented information can make it difficult for analysts to identify critical events, understand severity, investigate causes and prioritize responses. The proposed interface consolidates key indicators, prioritizes alerts and provides investigation context across desktop, tablet and mobile.

## Target users
- **Risk analyst:** monitors incoming risk alerts, investigates suspicious transactions, reviews customer risk profiles and updates case status.
- **Risk manager:** reviews institutional risk exposure, monitors thresholds, assigns work and reviews reports.
- **Compliance officer:** reviews compliance-related alerts, customer activity and investigation history.

These are hypothetical design personas, not research interview participants or actual company employees.

## Information architecture
- Overview
- Live Monitoring
- Risk Alerts
- Transactions
- Customer Risk
- Risk Analytics
- Investigation Cases
- Reports
- Settings

## Core user journeys
1. **Critical alert investigation:** Overview → Critical alert → Alert detail → Review risk factors → Review related transaction → Assign investigation → Update status → Add notes → Save.
2. **Transaction monitoring:** Live Monitoring → Search/filter → Select transaction → Review detail → Open related alert if applicable.
3. **Customer risk assessment:** Customer Risk → Search customer → Open profile → Review risk score, transaction history and related alerts.
4. **Risk reporting:** Analytics → Select period/category → Review trends → Generate report → Export CSV.

## Functional requirements
- FR-01 Risk overview dashboard.
- FR-02 Alert presentation and severity classification.
- FR-03 Transaction monitoring table.
- FR-04 Alert search and filtering.
- FR-05 Alert detail and investigation view.
- FR-06 Customer risk profile.
- FR-07 Risk trend analytics.
- FR-08 Alert assignment and status tracking.
- FR-09 Report export interface.
- FR-10 Responsive layouts.

## Non-functional requirements
- Clear hierarchy and scannable information density.
- Responsive behavior across desktop, tablet and mobile.
- Accessible contrast, keyboard focus and non-color status cues.
- Consistent reusable components and design tokens.
- Clear loading, empty, error, offline and stale-data states in a production implementation.
- Sensitive customer data should be masked and access should be role-aware.

## Severity model (illustrative)
- Critical: immediate attention.
- High: priority review.
- Medium: review required.
- Low: monitor.

The prototype uses illustrative scores and thresholds. They are not validated financial risk models.

## User stories
- As an analyst, I want to see active alerts so I can prioritize investigations.
- As an analyst, I want to filter transactions by risk score so I can locate unusual activity.
- As an analyst, I want to inspect customer profiles so I can understand risk context.
- As an analyst, I want to assign an alert and record notes so investigation ownership is clear.
- As a manager, I want to view risk exposure and historical trends so I can understand institutional risk.
- As a compliance officer, I want to review compliance-related alerts and case histories so exceptions can be examined.

## Acceptance criteria
- KPI cards and charts display coherent sample data.
- Alert rows open an alert detail view.
- Search and filters update displayed sample records.
- Assignment and case status controls can be changed.
- Notes can be added in the prototype session.
- Customer and transaction information is accessible from the relevant modules.
- Layout adapts at desktop, tablet and mobile widths.
- Risk status is communicated by text as well as color.

## Responsive design
- Desktop reference: 1440px; expanded sidebar, multi-column charts, full data tables.
- Tablet reference: 1024px; collapsible sidebar, compact data density, adapted charts.
- Mobile reference: 390px; priority-first content, stacked cards, simplified navigation and horizontally scrollable dense tables where appropriate.

## Research references to verify and cite in final submission
Use current official publications and record exact document titles, dates and relevant sections in the final report:
- Reserve Bank of India: operational risk management and operational resilience guidance.
- Basel Committee on Banking Supervision: Principles for the Sound Management of Operational Risk.
- Financial Action Task Force: risk-based approach and AML/CFT guidance.
- W3C: Web Content Accessibility Guidelines (WCAG) 2.2.
- NIST: Cybersecurity Framework 2.0.

Do not state that the prototype is certified, compliant, connected to live data or validated by a financial institution.
