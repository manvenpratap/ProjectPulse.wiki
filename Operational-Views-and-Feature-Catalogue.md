# Operational Views & Feature Catalogue

> **Architecture Overview**: ProjectPulse unifies 10 specialized governance views into a single cohesive cockpit, sharing the reactive global state tree `P` with sub-millisecond switching performance.

```mermaid
flowchart TD
    subgraph OperationalViews["10 Specialized Workstation Views"]
        V1["1. Executive Dashboard & Strategic Matrix"]
        V2["2. Live Insights & Velocity Analytics"]
        V3["3. Software Deliveries (PDN Release Workstation)"]
        V4["4. Reports & Board Packs Generator"]
        V5["5. Intelligent Weekly Scheduler & Conflict Resolver"]
        V6["6. Unified RAID Register (Risks, Assumptions, Issues, Deps)"]
        V7["7. Hierarchical Task Matrix & Interactive Gantt"]
        V8["8. Team Capacity Hub & Member Load Heatmaps"]
        V9["9. Defect Tracker & Severity Matrix"]
        V10["10. Audit & Activity Forensic Journal"]
    end

    StateP[("Central Reactive State 'P'")]
    OperationalViews <--> StateP
```

---

## 1. Executive Dashboard & Strategic Matrix

The primary executive control center provides instant situational awareness across overall project health:
* **Project Health Dial**: Real-time composite score (0–100) calculated from schedule variance, open critical defects, budget burn rate, and unmitigated S1 risks.
* **Delivery Confidence Gauge**: Predictive likelihood of hitting planned release deadlines based on 4-week historical velocity.
* **Strategic Module Status Matrix (`dash-msm-main`)**: 
  * Cross-references functional Modules (rows) with Technical Layers (columns).
  * Five dynamic analytical modes: **Status**, **Progress %**, **Task Volume**, **Effort (Est vs Act)**, and **GUI Screens**.
  * Viewport-clamped tooltips with sub-pixel stable inset highlights that prevent document scroll churn.
* **What-If Predictive Sandbox**: Slider-driven simulation allowing PMs to model the impact of team expansion, scope reduction, or schedule compression in real time.

---

## 2. Live Insights & Velocity Analytics

Deep analytical engine for technical project leaders and PMO directors:
* **Earned Value Management (EVM)**: Computes Planned Value (PV), Earned Value (EV), Actual Cost (AC), Cost Performance Index (CPI), and Schedule Performance Index (SPI).
* **Burnup & Burndown Trajectories**: Dual-axis vector curves tracking cumulative scope vs. completed story points over rolling 8-week sprints.
* **4-Week Velocity Rolling Average**: Eliminates sprint volatility by computing smoothed delivery velocity.
* **Module Delivery Pace**: Identifies trailing modules and architectural bottlenecks across backend and frontend engineering squads.

---

## 3. Software Deliveries & Deployment Schedule (ALM / PDN)

Dedicated release workstation for packaging software deliverables and release governance:
* **Project Delivery Notes (PDN) Packaging**: Bundles completed features, acceptance criteria, test sign-offs, and rollback plans into clean release manifests.
* **Perspective Heatmaps**: Pivot deliveries across three visual angles:
  1. **By Module**: Shows functional delivery readiness.
  2. **By Target Version**: Tracks release candidates (e.g., v1.0.0-RC1).
  3. **By Deployment Phase**: Tracks Dev, QA, Staging, and Production rollouts.
* **Smoke Test Tracking**: Step-by-step verification checklist required before formal release sign-off.

---

## 4. Reports & Board Packs

Generates executive-ready governance assets with one click:
* **Weekly Stakeholder Deck**: Auto-compiled progress brief summarizing milestones completed, blockers escalated, and upcoming 14-day deliverables.
* **Milestone Checklist**: RAG (Red/Amber/Green) tracking of contractual commitments.
* **Multi-Tab Excel Export**: Generates production-ready, styled workbooks containing all tasks, defects, RAID items, and financial logs.

---

## 5. Intelligent Weekly Scheduler & Conflict Resolver

Resource scheduling engine designed to eliminate resource over-allocation:
* **Interactive Resource Heatmap**: Visualizes daily FTE load per team member, highlighting days with >100% capacity in amber or red.
* **Automated Conflict Resolver**:
  * **Auto-Sequence**: Automatically re-orders conflicting tasks based on dependency logic and priority.
  * **Smart Reassignment**: Identifies idle team members with matching skill tags and proposes reassignment.
  * **Cascading Date Shifting**: Pushes downstream dependent tasks automatically when an upstream deadline slips.

---

## 6. Unified RAID Register

Comprehensive risk governance framework aligned with international PM standards:
* **Risk 5×5 Scoring Matrix**: Automatic calculation of Threat Severity based on Probability (1–5) and Impact (1–5).
* **Assumptions & Dependencies**: Tracks external third-party dependencies, API hand-offs, and critical business assumptions.
* **Issues Log**: Escalation tracking for operational impediments currently impacting progress.

---

## 7. Hierarchical Task Matrix & Interactive Gantt Timeline

The primary work breakdown engine:
* **Multi-Tier WBS Tree**: Infinite-depth task hierarchy with automatic parent progress roll-up.
* **Interactive SVG Gantt Timeline**:
  * Pure SVG dependency curves (Finish-to-Start, Start-to-Start) with dynamic Bézier routing.
  * Critical path visualization with zero-slack highlights.
  * Baseline vs. Actual comparison overlays.
* **Spreadsheet-Style Inline Editing**: Tab/Enter navigation, cell copy-pasting, and batch date adjustments.

---

## 8. Team Capacity Hub

Human resource optimization and workload balancing:
* **FTE Load Distribution**: Aggregates committed task hours against weekly available hours per team member.
* **Leave Calendar**: Logs planned PTO and holidays, automatically excluding non-working days from task duration calculations.
* **Skills Matrix**: Cross-references team proficiencies against task technical layers to ensure optimal assignments.

---

## 9. Defect Tracker & Quality Matrix

Software defect lifecycle and triage hub:
* **Severity Classification**: S1 (Critical Blocker), S2 (Major Impairment), S3 (Minor Flaw), S4 (Cosmetic).
* **Parent Task Linkage**: Links bugs directly to functional WBS tasks, adjusting the parent task health indicator.
* **Root-Cause Classification**: Categorizes defects by architectural origin (Frontend, Backend, Database, Security, 3rd Party API).

---

## 10. Audit & Activity Forensic Journal

Complete auditability and state history:
* **Chronological Event Stream**: Every task edit, status update, file import, and schedule shift is logged with timestamps.
* **Undo / Redo Integration**: Snapshot history allows stepping backward and forward through session modifications.
