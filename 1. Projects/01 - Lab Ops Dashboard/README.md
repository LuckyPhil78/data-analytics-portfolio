# Laboratory Operations Dashboard

## Overview

This portfolio project demonstrates the development of a **Power BI laboratory operations dashboard** using a completely fictional geotechnical laboratory dataset.

The dataset models three years of laboratory activity and simulates the operational complexity of a soil-testing laboratory working within an **AS 1289-focused testing scope**.

The project follows the laboratory workflow:

**Project → Batch → Sample → Test Event → Test Result → Invoice**

It also incorporates staff competency, laboratory equipment, calibration history, project-specific pricing and historical fee schedules.

> **Disclaimer:** All organisations, people, projects, samples, equipment identifiers, results, financial information and operational records used in this project are fictional. The dataset does not represent or derive from the operations of any real employer, laboratory, client or project.

---

## Project Objectives

The objective of this project is to demonstrate practical data analytics and Power BI skills using a dataset that resembles a real operational environment.

The model supports analysis of:

- Laboratory workload and throughput
- Sample and batch volumes
- Testing turnaround time
- On-time completion performance
- Workload by AS 1289 test method
- Technician workload
- Staff competency coverage
- Equipment availability
- Calibration and verification compliance
- Project and client activity
- Laboratory revenue
- Project-specific pricing and discounts
- Historical fee changes
- Invoiced versus potentially unbilled work

---

## Dataset

The fictional dataset contains approximately:

| Area | Records |
|---|---:|
| Staff | 29 |
| Clients | 56 |
| Projects | 132 |
| Batches | 2,350 |
| Samples | 7,064 |
| Test Events | 19,801 |
| Test Results | 39,109 |
| Equipment | 68 |
| Calibration Records | 260 |
| Invoices | 1,750 |
| Invoice Lines | 19,017 |

The operational data covers **1 January 2023 to 31 December 2025**.

---

## Laboratory Workflow

Samples do not directly represent individual tests. Samples arrive at the laboratory as part of a **batch**, with each batch associated with a project.

A single sample may have multiple test events. Individual test events may also generate multiple result records, allowing the model to represent tests such as particle-size distribution and compaction where one test procedure can generate several measured data points.

```mermaid
flowchart LR
    P[Project] --> B[Batch]
    B --> S[Sample]
    S --> T1[Moisture Content]
    S --> T2[Particle Size Distribution]
    S --> T3[Atterberg Limits]
    S --> T4[Compaction]
    T1 --> R1[Test Result]
    T2 --> R2[Multiple Result Points]
    T3 --> R3[Test Result]
    T4 --> R4[Multiple Result Points]
```

---

## AS 1289 Testing Scope

The fictional laboratory is modelled around soil testing broadly associated with the **AS 1289 series**.

Test categories represented include:

- Sample preparation
- Moisture content
- Atterberg limits
- Particle-size distribution
- Soil physical properties
- Compaction
- Density
- California Bearing Ratio (CBR)
- Strength testing

AS 1289 references are included only as high-level method identifiers for data modelling purposes.

> The dataset does not reproduce Standards Australia test procedures, requirements or proprietary standard content. Current licensed standards should be consulted for authoritative testing requirements.

---

## Equipment and Calibration

Laboratory equipment is modelled as a separate dimension, with equipment types aligned to the testing activities they support.

Examples include:

- Laboratory drying ovens
- Electronic balances
- Liquid-limit devices
- Sieve shakers and sieve sets
- Hydrometer equipment
- Standard and modified compaction moulds
- Compaction rammers
- CBR moulds and loading frames
- Load cells and displacement transducers
- Compression and triaxial equipment
- Sand-replacement equipment
- Density gauges

Equipment is linked to methods through a **Method-Equipment bridge table**. A separate calibration-history fact table allows equipment to have multiple calibration, verification or check events over time.

This supports analysis of equipment approaching calibration expiry, failed calibrations, calibration compliance and method dependencies.

---

## Staff and Competency

The dataset includes both current and former laboratory staff. Staff can participate in operations as technicians, reviewers, sample receivers and project managers.

A **Staff Competency bridge** links staff with test methods, supporting analysis of competency coverage, review dates and capability risks.

---

## Commercial Model

Completed and chargeable test events can generate invoice lines, which roll up to project invoices.

Revenue can therefore be analysed by:

- Project
- Client
- Test method
- Method category
- Month or year
- Standard versus negotiated pricing

### Slowly Changing Dimensions

Laboratory fees are modelled using **Type 2 Slowly Changing Dimensions (SCD2)**:

1. **Standard Fee Schedule**
2. **Project Fee Agreement**

Rather than overwriting an existing rate when pricing changes, a new version is created with its own effective date range. Invoice lines retain the applicable fee surrogate key and applied rate, preserving historical pricing.

---

## Power BI Semantic Model

The Power BI model separates source data into dimensions, facts and bridge tables.

### Principal dimensions

- `DimDate`
- `DimClient`
- `DimProject`
- `DimStaff`
- `DimMethod`
- `DimEquipment`
- `DimFeeSchedule`
- `DimProjectFee`

### Principal fact tables

- `FactBatch`
- `FactSample`
- `FactTestEvent`
- `FactTestResult`
- `FactCalibration`
- `FactInvoice`
- `FactInvoiceLine`

### Bridge tables

- `BridgeMethodEquipment`
- `BridgeStaffCompetency`

`FactTestEvent` is the principal operational fact, while `FactInvoiceLine` is the principal commercial fact.

Relationships are predominantly **one-to-many with single-direction filtering** to reduce ambiguity within the semantic model.

```mermaid
erDiagram
    DimClient ||--o{ DimProject : has
    DimProject ||--o{ FactBatch : receives
    DimProject ||--o{ FactSample : contains
    DimProject ||--o{ FactTestEvent : generates
    DimProject ||--o{ FactInvoice : billed
    DimProject ||--o{ FactInvoiceLine : charged
    DimProject ||--o{ DimProjectFee : pricing

    FactBatch ||--o{ FactSample : contains
    FactSample ||--o{ FactTestEvent : tested_by

    DimMethod ||--o{ FactTestEvent : defines
    DimStaff ||--o{ FactTestEvent : performs
    DimDate ||--o{ FactTestEvent : completed_on
    FactTestEvent ||--o{ FactTestResult : produces

    DimEquipment ||--o{ FactCalibration : calibrated_by
    DimDate ||--o{ FactCalibration : calibration_date

    DimMethod ||--o{ BridgeMethodEquipment : requires
    DimEquipment ||--o{ BridgeMethodEquipment : supports

    DimStaff ||--o{ BridgeStaffCompetency : holds
    DimMethod ||--o{ BridgeStaffCompetency : competency_for

    DimMethod ||--o{ DimFeeSchedule : priced_by
    DimMethod ||--o{ DimProjectFee : negotiated_for

    FactInvoice ||--o{ FactInvoiceLine : contains
    DimFeeSchedule ||--o{ FactInvoiceLine : standard_rate
    DimProjectFee ||--o{ FactInvoiceLine : project_rate
    DimDate ||--o{ FactInvoiceLine : charged_on
    FactTestEvent |o--o| FactInvoiceLine : billed_as

    DimClient {
        string Client_ID PK
    }
    DimProject {
        string Project_ID PK
        string Client_ID FK
    }
    DimStaff {
        string Staff_ID PK
    }
    DimMethod {
        string Method_ID PK
    }
    DimEquipment {
        string Equipment_ID PK
    }
    DimDate {
        date Date PK
    }
    FactBatch {
        string Batch_ID PK
        string Project_ID FK
    }
    FactSample {
        string Sample_ID PK
        string Batch_ID FK
        string Project_ID FK
    }
    FactTestEvent {
        string Test_Event_ID PK
        string Sample_ID FK
        string Project_ID FK
        string Method_ID FK
        string Technician_ID FK
    }
    FactTestResult {
        string Test_Result_ID PK
        string Test_Event_ID FK
    }
    FactCalibration {
        string Calibration_ID PK
        string Equipment_ID FK
    }
    BridgeMethodEquipment {
        string Method_ID PK, FK
        string Equipment_ID PK, FK
    }
    BridgeStaffCompetency {
        string Staff_ID PK, FK
        string Method_ID PK, FK
    }
    DimFeeSchedule {
        int Fee_Schedule_Key PK
        string Method_ID FK
    }
    DimProjectFee {
        int Project_Fee_Key PK
        string Project_ID FK
        string Method_ID FK
    }
    FactInvoice {
        string Invoice_ID PK
        string Project_ID FK
    }
    FactInvoiceLine {
        string Invoice_Line_ID PK
        string Invoice_ID FK
        string Project_ID FK
        string Test_Event_ID FK
        int Fee_Schedule_Key FK
        int Project_Fee_Key FK
    }
```

> The README diagram intentionally omits several role-playing relationships to remain readable. The Power BI model can use inactive relationships or dedicated role-playing dimensions for dates such as Requested, Started, Due and Completed, and staff roles such as Technician and Reviewer.

---

## Date Modelling

A dedicated date dimension is used rather than relying on Power BI Auto Date/Time.

Relevant date roles include:

- Batch received date
- Sampling date
- Test requested date
- Test started date
- Test completed date
- Test due date
- Calibration date
- Next calibration due date
- Invoice date
- Charge date

Primary reporting relationships can remain active, while secondary date relationships can be inactive and activated in DAX when required.

---

## Example Measures

```DAX
Test Events =
COUNTROWS ( FactTestEvent )
```

```DAX
Completed Tests =
CALCULATE (
    [Test Events],
    FactTestEvent[Test_Status] = "Completed"
)
```

```DAX
On-Time % =
DIVIDE (
    [On-Time Tests],
    [Completed Tests]
)
```

```DAX
Revenue Ex GST =
SUM ( FactInvoiceLine[Line_Amount_Ex_GST_AUD] )
```

```DAX
Effective Discount % =
DIVIDE (
    [Discount Value],
    [Standard Value]
)
```

Additional measures support turnaround time, testing volumes, equipment calibration, competency coverage and unbilled work.

---

## Data Quality and Power Query

The source dataset intentionally contains a small amount of **dirty data** so data preparation forms part of the project rather than presenting Power BI with an unrealistically perfect source.

Examples include:

- Duplicate identifiers
- Leading and trailing whitespace
- Missing values
- Inconsistent capitalisation
- Malformed dates
- Missing GPS coordinates
- Decimal-format inconsistencies
- Overlapping SCD2 effective dates
- Pricing inconsistencies
- Historical timing anomalies

These provide opportunities to demonstrate data profiling, Power Query transformations, referential-integrity checks, duplicate handling, data-type validation, standardisation and effective-date logic.

---

## Proposed Dashboard Pages

### 1. Executive Overview

Headline KPIs for samples received, tests completed, on-time percentage, average turnaround time, active projects, revenue and unbilled work.

### 2. Laboratory Operations

Analysis of workload, test volumes, turnaround times and backlog.

### 3. Projects & Clients

Project activity, geographic distribution, client workload and project revenue.

### 4. Staff & Competency

Technician workload, competencies and capability coverage.

### 5. Equipment & Calibration

Equipment status, upcoming calibrations, failures and method dependencies.

### 6. Commercial Performance

Revenue, invoice trends, fee changes, project discounts and standard-versus-actual pricing.

### 7. Data Quality

Data-cleansing and validation issues identified and resolved before reporting.

---

## Tools and Technologies

- Microsoft Power BI
- Power Query / M
- DAX
- Microsoft Excel
- Dimensional data modelling
- Star-schema design
- Type 2 Slowly Changing Dimensions
- Data profiling and cleansing
- Data visualisation

---

## Repository Structure

```text
laboratory-operations-dashboard/
|
├── README.md
├── data/
│   ├── raw/
│   └── cleaned/
|
├── power-bi/
│   └── laboratory-operations-dashboard.pbix
|
├── documentation/
│   ├── data-dictionary.xlsx
│   ├── semantic-model.png
│   └── dashboard-screenshots/
|
└── assets/
    └── images/
```

---

## Key Skills Demonstrated

### Data Engineering

- Data cleansing and transformation
- Referential-integrity validation
- Multiple-grain datasets
- Effective-date processing

### Data Modelling

- Fact and dimension design
- Star-schema modelling
- Bridge tables
- Role-playing dimensions
- SCD Type 2 dimensions
- Relationship and filter-context management

### Analytics

- DAX measure development
- Operational KPI design
- Turnaround-time analysis
- Commercial and revenue analysis
- Equipment and competency analysis

### Data Visualisation

- Dashboard design
- KPI reporting
- Operational trend analysis
- Geographic project analysis
- Exception and compliance reporting

---

## Disclaimer

This project is intended solely as a **data analytics and Power BI portfolio project**.

All names, organisations, projects, locations, staff records, samples, test results, equipment identifiers, calibration records, pricing arrangements, invoices and financial figures are synthetic.

Any resemblance to real organisations, projects, laboratories, employees or commercial arrangements is coincidental.


## 🔄 Updates & Revisions
| Date      | Version | Change Summary |
|-----------|---------|----------------|
| YYY-MM-DD | v1      | Initial upload |
