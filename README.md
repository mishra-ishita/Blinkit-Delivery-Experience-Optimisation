# Blinkit-Delivery-Experience-Optimisation
**An end-to-end Data Analytics and Associate Product Management case study**

**Tools:** PostgreSQL · Power BI · Lovable · Product Requirements Document (PRD)

## Project Overview

This project explores delivery delays and dark-store capacity challenges in a quick-commerce environment.

The objective was to understand why delivery times were exceeding promised timelines, identify operational bottlenecks using data, and translate the findings into a product solution that could help operations teams make better decisions while keeping customers informed.

I approached this project from two perspectives:
- **Data Analytics:** Investigating delivery performance, identifying patterns and analysing store-level workload.
- **Product Management:** Defining the problem, documenting requirements and designing a proposed operational solution with a customer-facing Dynamic ETA experience.

## Business Problem

Quick-commerce platforms depend on fast and reliable deliveries. However, high order volumes and uneven store workloads can create operational pressure, affecting delivery timelines and customer experience.

The key questions explored in this project were:

- How far are actual delivery times from promised timelines?
- Which zones and time periods experience higher delivery pressure?
- Are dark-store capacity constraints contributing to delays?
- How can operations teams identify and respond to workload bottlenecks?
- How can customers receive more realistic delivery estimates?

## Analytical Approach

### 1. SQL Analysis – PostgreSQL

Used PostgreSQL to analyse delivery records and store workload.

The analysis covered:
- Delivery performance and SLA tracking.
- Average delivery time and delay distribution.
- Zone-wise delivery performance.
- Hourly workload patterns.
- Orders-per-picker analysis.
- Identification of high-pressure zone and hour combinations.

**Key findings:**

| Metric | Finding |
|---|---:|
| Average actual delivery time | 14.85 minutes |
| Average promised delivery time | 12.85 minutes |
| Average delivery delay | 2 minutes |
| Delivered orders experiencing delays | 97.45% |
| Highest identified workload | 46 orders per picker |
| Highest-pressure combination | East Zone, 20:00 |

The 97.45% figure is calculated using delivered orders as the denominator.

### 2. Power BI – Operational Dashboards

Developed dashboards to make the SQL findings easier to monitor and interpret.

The dashboard is organised into three analytical areas:

- **Overall Order Performance:** Delivery KPIs, delay distribution and order status.
- **Zone Performance:** Comparison of delivery performance across operational zones.
- **Store Workload & Peak Hours:** Workload patterns, orders per picker and high-pressure periods.

The dashboards help connect delivery performance with operational workload rather than looking at delivery delays in isolation.

## Key Insights

The analysis highlighted three important observations:

1. **Delivery delays were widespread:** Average actual delivery time exceeded the average promised time by 2 minutes.
2. **Workload varied across zones:** West had the highest zone-level average workload at 12.54 orders per picker.
3. **Peak-hour pressure was more concentrated:** East Zone reached 46 orders per picker at 20:00, indicating a specific capacity pressure point.

These findings suggested that operational capacity monitoring and better workload visibility could be useful areas for product intervention.

## Product Discovery – From Analysis to Solution

After identifying the operational patterns, I translated the findings into a proposed product concept.

### Proposed Solution: Smart Operations & Dynamic ETA Platform

The proposed solution connects two experiences:

**A. Store Operations Dashboard**

Designed for operations managers to:
- Monitor delivery performance and store workload.
- Identify high-pressure zones and peak-hour periods.
- Review capacity alerts.
- Evaluate operational interventions.
- Track actions taken by the operations team.

**B. Customer-Facing Dynamic ETA**

Designed to:
- Display updated delivery estimates.
- Communicate when delivery may take longer than expected.
- Provide a clearer view of order progress.
- Set more realistic customer expectations.

The Dynamic ETA scenarios in the prototype are illustrative product simulations, not a deployed or validated prediction model.

## Product Documentation – PRD

Created a Product Requirements Document to define how the proposed solution should work.

The PRD covers:
- Problem statement and product objectives.
- Target users and user needs.
- Functional requirements.
- User stories and acceptance criteria.
- Alert prioritisation and operational workflows.
- Success metrics and MVP scope.
- Assumptions, edge cases and non-functional requirements.

This helped translate analytical findings into defined product requirements and user workflows.

## Prototype – Lovable

Built an interactive prototype to demonstrate the proposed product experience.

The prototype includes:

1. **Operations Overview:** Delivery performance and operational alerts.
2. **Store Capacity:** Zone-level workload and capacity monitoring.
3. **Peak Hour Analysis:** Identification of high-pressure time periods.
4. **Operational Actions:** Review and tracking of proposed interventions.
5. **Dynamic ETA:** Customer-facing delivery estimate experience.
6. **Order Performance:** Delivery metrics and order-level performance.

The prototype demonstrates the proposed workflow; it is not connected to Blinkit's internal operational systems.

## Success Metrics

The following metrics could be used to evaluate the solution if implemented in a real operational environment.

| Area | Proposed Success Metric |
|---|---|
| Delivery Performance | Average delivery delay |
| SLA | Percentage of orders delivered within promised time |
| Store Operations | Orders per picker during peak hours |
| Alert Effectiveness | Time taken to respond to capacity alerts |
| Customer Experience | ETA accuracy |
| Customer Experience | Delivery-related cancellations |

These are proposed evaluation metrics, not measured product outcomes.

## Limitations & Next Steps

This project demonstrates an analytical and product-design approach using a portfolio case study.

Potential next steps include:
- Validate workload thresholds with real operational data.
- Test the impact of capacity interventions.
- Develop and evaluate an ETA prediction model.
- Measure customer response to updated delivery estimates.
- Integrate live store and order data for real-time monitoring.

## What I Learned

This project helped me understand how analytical findings can be translated into product decisions.

Instead of stopping at identifying delivery delays, I worked through the broader process: analysing the problem, identifying operational bottlenecks, defining user needs, documenting requirements and building a prototype to demonstrate the proposed solution.

It gave me practical exposure to both the analytical and product sides of solving an operational problem.

---

**Project Focus:** Data Analytics · Product Analytics · Root Cause Analysis · Product Discovery · PRD · Dashboard Development · Product Prototyping
