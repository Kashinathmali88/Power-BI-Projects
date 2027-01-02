# Supply Chain & Delivery Performance Analysis

## Project Overview

**Company:** SwiftLogix Supply Chain Solutions (fictional)\
**Project Type:** Intermediate Business Data Analysis\
**Tools:** Microsoft Excel, Power Query, Power BI, DAX\
**Dataset Period:** 1 January 2024 -- 31 December 2026\
**Orders:** 20,000\
**Data Type:** Synthetic training data

This project analyzes the operational performance of a fictional
logistics and supply chain company. It focuses on delivery reliability,
order fulfillment, warehouse operations, inventory-related shortages,
and delivery partner performance.

The goal is to move beyond reporting operational numbers and use data to
explain **what happened, why it happened, and what the business should
do next**.

------------------------------------------------------------------------

## 1. Business Background

SwiftLogix Supply Chain Solutions provides warehousing, order
fulfillment, transportation, and delivery services to customers across
multiple regions.

Its operating process includes:

1.  Receiving customer orders.
2.  Assigning orders to warehouses.
3.  Picking, packing, and preparing products.
4.  Dispatching shipments through delivery partners.
5.  Delivering orders to customers.
6.  Managing delayed, incomplete, failed, and cancelled orders.

Management has observed inconsistent delivery performance and wants a
clearer view of the operational factors affecting service levels and
costs.

The company needs an analysis that brings together order, order-line,
customer, product, warehouse, and shipment information.

------------------------------------------------------------------------

## 2. Problem Statement

SwiftLogix Supply Chain Solutions is experiencing operational
inefficiencies across its supply chain and delivery operations. The
company is facing delivery delays, incomplete order fulfillment, and
inventory-related stock shortages across different warehouses and
regions.

These issues may affect customer satisfaction, increase operational
costs, and reduce the company's ability to deliver orders within
promised timelines.

Management currently lacks a consolidated view of which regions,
warehouses, product categories, and delivery partners are associated
with weaker delivery and fulfillment performance.

The objective of this project is to analyze historical order,
order-detail, customer, product, warehouse, and shipment data to measure
supply chain performance, investigate the factors associated with
delivery delays and incomplete orders, compare warehouse and delivery
partner performance, and provide actionable recommendations to improve
operational efficiency.

**The analysis will test possible causes rather than assume that any one
factor is responsible.**

------------------------------------------------------------------------

## 3. Business Objectives

-   Measure on-time delivery and OTIF performance.
-   Quantify late, failed, pending, cancelled, and incomplete orders.
-   Measure order-to-delivery lead time and order-to-dispatch processing
    time.
-   Compare delivery performance across regions and delivery partners.
-   Compare warehouse fulfillment performance.
-   Investigate the relationship between stockout flags and incomplete
    fulfillment.
-   Understand delivery costs across partners and regions.
-   Recommend practical actions supported by the analysis.

------------------------------------------------------------------------

## 4. Stakeholders and Their Questions

  -----------------------------------------------------------------------
  Stakeholder             Main concern            Questions the analysis
                                                  should answer
  ----------------------- ----------------------- -----------------------
  Operations Manager      Overall operational     What is the on-time
                          performance             delivery rate? How many
                                                  orders are late,
                                                  failed, pending, or
                                                  cancelled? Is
                                                  performance improving
                                                  over time?

  Warehouse Manager       Warehouse efficiency    Which warehouses have
                          and fulfillment         the highest
                                                  incomplete-order rate?
                                                  Which warehouses have
                                                  more stockout-flagged
                                                  orders?

  Logistics Manager       Delivery partner and    Which delivery partners
                          transport performance   have the best on-time
                                                  rate? Which have the
                                                  longest lead time or
                                                  highest failed-delivery
                                                  rate?

  Finance Manager         Delivery and operating  What is the average
                          costs                   delivery cost? Which
                                                  regions or partners
                                                  have higher delivery
                                                  costs?

  Business Head           Service quality and     What are the main
                          improvement priorities  operational problem
                                                  areas? Which
                                                  improvements should be
                                                  prioritized?
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 5. Dataset Description

The project contains six related CSV files.

  -----------------------------------------------------------------------------
  File                                   Rows Grain            Purpose
  --------------------- --------------------- ---------------- ----------------
  `Orders.csv`                         20,000 One row per      Order dates,
                                              order            customer,
                                                               warehouse,
                                                               priority,
                                                               status, shipping
                                                               cost, stockout
                                                               flag,
                                                               fulfillment
                                                               status

  `Order_Details.csv`                  46,466 One row per      Ordered,
                                              product line in  shipped, and
                                              an order         delivered
                                                               quantities;
                                                               product; unit
                                                               cost and price;
                                                               line-level
                                                               stockout flag

  `Products.csv`                          200 One row per      Product name,
                                              product          category,
                                                               subcategory,
                                                               unit cost, and
                                                               unit price

  `Customers.csv`                       2,000 One row per      Customer name,
                                              customer         city, state
                                                               grouping,
                                                               region, and
                                                               segment

  `Warehouses.csv`                         10 One row per      Warehouse name,
                                              warehouse        city, region,
                                                               capacity, and
                                                               tier

  `Shipments.csv`                      20,000 One row per      Delivery
                                              order shipment   partner,
                                                               dispatch date,
                                                               actual delivery
                                                               date, delivery
                                                               status, and
                                                               delivery cost
  -----------------------------------------------------------------------------

### Dataset period and assumptions

-   Order dates cover 1 January 2024 through 31 December 2026.
-   There are 20,000 unique orders.
-   The generated dataset assumes one shipment per order.
-   The data is synthetic and is intended for learning and portfolio
    demonstration.
-   A small number of descriptive fields contain blanks, extra spaces,
    or inconsistent capitalization for data-cleaning practice.
-   Primary and foreign keys are retained so the tables can be related
    reliably.
-   Blank dispatch or delivery dates for orders that were not dispatched
    or delivered are intentional.

### Important field notes

-   `Orders[Stockout_Flag]` is an order-level indicator: it is Yes if at
    least one order line was flagged as a stockout.
-   `Order_Details[Stockout_Flag]` is a product-line-level indicator.
-   `Orders[Fulfillment_Status]` contains `Complete`, `Incomplete`, or
    `Not Fulfilled`.
-   `Shipments[Delivery_Status]` contains `Delivered`, `Failed`,
    `Pending`, or `Cancelled`.
-   `Orders[Shipping_Cost]` and `Shipments[Delivery_Cost]` are separate
    fields. Do not assume they represent the same charge; investigate
    and document which one is used for each cost analysis.

------------------------------------------------------------------------

## 6. Data Model and Relationships

Use these relationships in Power BI:

  One side     Many side       Key
  ------------ --------------- ----------------
  Customers    Orders          `Customer_ID`
  Warehouses   Orders          `Warehouse_ID`
  Orders       Order_Details   `Order_ID`
  Products     Order_Details   `Product_ID`
  Orders       Shipments       `Order_ID`

Recommended relationship cardinality:

-   Customers (1) → Orders (\*)
-   Warehouses (1) → Orders (\*)
-   Orders (1) → Order_Details (\*)
-   Products (1) → Order_Details (\*)
-   Orders (1) → Shipments (1), based on the one-shipment-per-order
    dataset assumption.

Create a separate Date table in Power BI. Use it for order-date analysis
and, where needed, role-playing date relationships for dispatch and
actual delivery dates. Avoid joining the fact tables directly to each
other in ways that create ambiguous filter paths.

------------------------------------------------------------------------

## 7. Business Questions

### A. Descriptive Analysis --- What happened?

1.  How many orders were received during the analysis period?
2.  How many orders were delivered, failed, pending, or cancelled?
3.  What percentage of delivered orders arrived on or before the
    expected date?
4.  What percentage of all orders achieved OTIF?
5.  What is the average order-to-delivery lead time?
6.  How many orders were incomplete?
7.  Which regions received the most orders?
8.  Which delivery partners handled the most shipments?
9.  How did delivery performance change month over month and year over
    year?
10. What is the average delivery cost?

### B. Diagnostic Analysis --- Why did it happen?

1.  Do delivery partners differ in their on-time delivery performance?
2.  Do some regions experience longer delivery lead times?
3.  Are stockout-flagged orders more likely to be incomplete?
4.  Do warehouses differ in incomplete fulfillment rates?
5.  Is longer order-to-dispatch processing time associated with late
    delivery?
6.  Does delivery performance differ by order priority?
7.  Which product categories have more incomplete quantities?
8.  Are delivery costs higher for certain regions or partners?

### C. Prescriptive Analysis --- What should the business do?

1.  Which delivery partners should be reviewed or considered for greater
    shipment allocation?
2.  Which warehouses should be prioritized for process or inventory
    investigation?
3.  Which regions need a delivery-capacity review?
4.  Where should the company investigate dispatch-process delays?
5.  What actions could improve OTIF and reduce incomplete fulfillment?
6.  Which operational KPIs should management monitor regularly?

------------------------------------------------------------------------

## 8. Hypotheses to Test

These are hypotheses, not established findings. The analysis must
confirm, reject, or qualify each one.

  -----------------------------------------------------------------------
  ID                      Hypothesis              How it will be tested
  ----------------------- ----------------------- -----------------------
  H1                      Some delivery partners  Compare delivered
                          have a higher           orders' on-time rates
                          late-delivery rate than by partner, using
                          others.                 comparable date periods
                                                  and order volumes.

  H2                      Warehouses with more    Compare order-level
                          stockout-flagged orders stockout incidence and
                          have higher incomplete  incomplete fulfillment
                          fulfillment rates.      by warehouse. Treat
                                                  this as an association,
                                                  not proof of causation.

  H3                      Some regions have       Compare average and
                          longer delivery lead    median
                          times.                  order-to-delivery days
                                                  by customer region.

  H4                      Longer                  Compare dispatch
                          order-to-dispatch       processing days for
                          processing time is      on-time and late
                          associated with late    delivered orders.
                          delivery.               

  H5                      Delivery performance    Compare on-time
                          differs by order        delivery and OTIF
                          priority.               across High, Medium,
                                                  and Low priority
                                                  orders.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 9. KPIs and Definitions

Use consistent definitions and denominators throughout the report.

  -----------------------------------------------------------------------
  KPI                                 Definition
  ----------------------------------- -----------------------------------
  Total Orders                        Distinct count of `Order_ID` in
                                      Orders

  Delivered Orders                    Orders with
                                      `Order_Status = Delivered`

  On-Time Delivered Orders            Delivered orders where Actual
                                      Delivery Date is on or before
                                      Expected Delivery Date

  On-Time Delivery Rate               On-Time Delivered Orders ÷
                                      Delivered Orders

  Late Delivery Rate                  Late Delivered Orders ÷ Delivered
                                      Orders

  OTIF Orders                         Delivered orders delivered on time
                                      and with total delivered quantity
                                      equal to total ordered quantity

  OTIF Rate                           OTIF Orders ÷ Total Orders; label
                                      this all-orders OTIF and state that
                                      undelivered orders do not qualify

  Delivered-Order OTIF Rate           OTIF Orders ÷ Delivered Orders;
                                      optionally show this as a separate
                                      delivered-only measure

  Average Order Lead Time             Average Actual Delivery Date minus
                                      Order Date, for delivered orders
                                      only

  Incomplete Delivered Orders         Delivered orders where total
                                      delivered quantity is less than
                                      total ordered quantity

  Incomplete Order Rate               Incomplete Delivered Orders ÷
                                      Delivered Orders

  Stockout Rate                       Orders with `Stockout_Flag = Yes` ÷
                                      Total Orders

  Average Dispatch Processing Time    Average Dispatch Date minus Order
                                      Date, for orders with a dispatch
                                      date

  Failed Delivery Rate                Failed dispatched orders ÷
                                      Dispatched Orders

  Average Delivery Cost               Average `Delivery_Cost` for
                                      dispatched shipments; document
                                      treatment of failed shipments

  Warehouse Fulfillment Rate          Fully fulfilled delivered orders ÷
                                      all orders assigned to the
                                      warehouse; also consider a
                                      delivered-only version and label it
                                      clearly
  -----------------------------------------------------------------------

### Calculation cautions

-   Use order-level quantities for OTIF. Aggregate order-line quantities
    by `Order_ID` before deciding whether an order was fulfilled in
    full.
-   Do not count a multi-line order multiple times when calculating
    order-level KPIs.
-   Do not treat pending or cancelled orders as late deliveries because
    they have no actual delivery date.
-   Keep failed, pending, cancelled, and delivered statuses distinct.
-   For lead time, use delivered orders with valid actual delivery
    dates.
-   For on-time delivery, compare actual and expected delivery dates,
    rather than relying only on a status label.
-   For stockout analysis, use the order-level flag once per order; do
    not sum line-level flags and call that an order count.
-   State the denominator and exclusions alongside each percentage.

------------------------------------------------------------------------

## 10. Data Quality and Cleaning Tasks

Use Excel for initial inspection and Power Query for repeatable
cleaning.

1.  Check the grain of each table.
2.  Verify primary-key uniqueness.
3.  Check foreign-key matches across related tables.
4.  Inspect missing values and distinguish intentional blanks from
    data-quality issues.
5.  Trim leading and trailing spaces.
6.  Standardize text casing and category labels.
7.  Confirm date columns are typed as dates.
8.  Confirm quantity, cost, capacity, and price columns are numeric.
9.  Check for negative or implausible quantities and costs.
10. Check that delivered quantity does not exceed shipped quantity or
    ordered quantity.
11. Check that dispatch dates do not precede order dates.
12. Check that actual delivery dates do not precede dispatch dates.
13. Document all transformations and business rules.

Do not delete every row containing a blank automatically. Some blank
dates are expected for orders that have not been dispatched or
delivered.

------------------------------------------------------------------------

## 11. Tools and Technologies

-   **Microsoft Excel:** Initial data inspection, sorting, filtering,
    pivot tables, and validation.
-   **Power Query:** Data cleaning, transformation, and repeatable ETL
    steps.
-   **Power BI:** Data modelling, DAX measures, interactive reports, and
    visualization.
-   **DAX:** KPI calculations, time intelligence, and comparative
    analysis.

------------------------------------------------------------------------

## 12. Dashboard Plan

The report will contain three pages.

### Page 1 --- Executive Overview

Purpose: Give management a quick summary of supply chain performance.

Suggested visuals: - KPI cards: Total Orders, Delivered Orders, On-Time
Delivery Rate, OTIF Rate, Average Lead Time. - Monthly order and
delivery trend. - Delivery status breakdown. - On-time delivery by
region. - Slicers for year, month, region, and priority.

### Page 2 --- Delivery Partner and Regional Performance

Purpose: Investigate delivery delays and logistics performance.

Suggested visuals: - On-time delivery rate by delivery partner. -
Average lead time by delivery partner. - Late deliveries by region. -
Failed delivery rate by partner. - Delivery cost by partner and
region. - Monthly delivery performance trend.

### Page 3 --- Warehouse and Fulfillment Performance

Purpose: Investigate warehouse efficiency, stockout flags, and
incomplete orders.

Suggested visuals: - Orders by warehouse. - Incomplete order rate by
warehouse. - Stockout rate by warehouse. - OTIF by warehouse. - Ordered
versus delivered quantities by product category. - Stockout-flagged
versus non-stockout order fulfillment comparison.

Use chart types according to the question: line charts for time trends,
bar charts for category comparisons, KPI cards for headline metrics, and
scatter plots for relationships between numerical measures. Avoid
clutter and unnecessary decoration.

------------------------------------------------------------------------

## 13. Expected Business Recommendations

Recommendations will be written only after testing the data. Possible
action areas include:

-   Review delivery partner allocation where on-time performance is
    consistently weak.
-   Investigate warehouse replenishment and stock availability where
    stockout flags and incomplete fulfillment occur together.
-   Review dispatch workflows where longer processing time is associated
    with late delivery.
-   Investigate regional delivery capacity where lead times are
    consistently high.
-   Monitor OTIF, on-time delivery, and incomplete fulfillment as
    recurring operational KPIs.

These are potential actions to investigate, not conclusions from the
dataset.

------------------------------------------------------------------------

## 14. Project Workflow

1.  Understand business background and define the problem.
2.  Inspect dataset grain, columns, and data quality.
3.  Perform initial exploration in Excel.
4.  Clean and transform the six tables using Power Query.
5.  Build the Power BI data model and Date table.
6.  Create DAX measures for the agreed KPIs.
7.  Perform descriptive analysis.
8.  Test the five hypotheses through diagnostic analysis.
9.  Build the three dashboard pages.
10. Summarize findings and provide evidence-based recommendations.

------------------------------------------------------------------------

## 15. Limitations

-   This is synthetic data created for practice and portfolio
    demonstration; it does not represent a real company's operations.
-   There is one shipment per order in this version.
-   There is no dedicated inventory movement or stock-on-hand history
    table. The stockout flag supports a basic stockout analysis but
    cannot establish inventory levels, replenishment timing, or the
    exact cause of shortages.
-   There is no promised dispatch date, so dispatch processing time can
    be measured, but dispatch SLA compliance cannot be evaluated.
-   There is no explicit delivery-attempt history or failed-delivery
    reason field.
-   Customer satisfaction and actual financial loss due to delays are
    not included.
-   Observed relationships should not be presented as proof of
    causation.

------------------------------------------------------------------------

## 16. Repository Structure

``` text
Supply Chain & Delivery Performance/
│
├── Dataset/
│   ├── Orders.csv
│   ├── Order_Details.csv
│   ├── Products.csv
│   ├── Customers.csv
│   ├── Warehouses.csv
│   └── Shipments.csv
│
├── Excel/
│   └── Data_Exploration.xlsx
│
├── Power BI/
│   └── Supply_Chain_Analysis.pbix
│
├── Dashboard Images/
│
└── README.md
```

------------------------------------------------------------------------

## 17. Project Outcome

By completing this project, the analysis will demonstrate the ability
to:

-   Translate a broad business concern into structured analytical
    questions.
-   Understand dataset grain and validate relational data.
-   Clean and transform multiple datasets using Power Query.
-   Build a relational data model in Power BI.
-   Develop operational KPIs using DAX.
-   Perform descriptive and diagnostic analysis.
-   Design an executive-ready interactive dashboard.
-   Communicate findings and propose practical, data-supported actions.

**The final objective is to explain what happened, why it happened, and
what the business should do next.**
