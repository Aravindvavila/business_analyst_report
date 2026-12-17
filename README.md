# business_analyst_report
Order Fulfillment Process Analysis – Business Analyst Internship at Swynex Technologies
# Business Analyst Internship – Task 01

## Order Fulfillment Process Analysis

**Organization:** Swynex Technologies  
**Role:** Business Analyst Intern  
**Task:** Task 01 – Map Current Process

## 1. Project Overview

This project focuses on understanding and analysing the existing order fulfillment process using the provided practice dataset.

The objective is to identify order stages, analyse team ownership, examine exceptions, perform data validation and create an As-Is process map.

## 2. Tools Used

- Microsoft Excel
- PivotTables
- Google Docs
- draw.io
- GitHub

## 3. Dataset Description

The practice dataset contains 160 records and five columns:

- order_id
- stage
- elapsed_hours
- owner
- exception

## 4. Analysis Performed

- Order distribution by stage.
- Order distribution by owner.
- Exception category analysis.
- Elapsed hours analysis.
- Data validation.

## 5. Validation Testing

Three validation scenarios were performed:

| Test ID | Scenario | Result |
|---|---|---|
| T01 | Normal Input | PASS |
| T02 | Missing or Empty Input | PASS |
| T03 | Constraint Violation | PASS |

## 6. Process Mapping

An As-Is process map was created to represent the preliminary order fulfillment workflow.

Received → Processing → Shipped → Completed

The sequence is an assumption based on the available stage names.

## 7. Key Findings

- Total records analysed: 160.
- Shipped stage contains 44 records.
- Team A handles 57 records.
- 65.63% of records contain an exception other than None.
- Average recorded elapsed time: 10.68 hours.

## 8. Deliverables

This repository contains:

- Original practice dataset.
- Data dictionary.
- Excel analysis.
- Validation testing.
- As-Is process map.
- Final project report.
- Supporting evidence.

## 9. Conclusion

The project provides an initial understanding of the order fulfillment process and identifies areas requiring further investigation, particularly exception handling and team handoffs.

**Prepared by:** Vavila Aravind
