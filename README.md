# Automated Accounts Payable Exception Reporting

## Project Overview

This project demonstrates how Microsoft Excel, Power Query, and Power BI
can be combined to identify discrepancies across invoice records,
payment transactions, and vendor information that require human review.

The solution brings together three source registers, applies automated
exception-detection rules in Power Query, and presents the resulting
exceptions in an interactive Power BI dashboard.

<img width="1277" height="764" alt="Screenshot 2026-12-12 153142" src="https://github.com/user-attachments/assets/d57583cf-b685-4502-8c88-ef2d396ef820" />


## Business Problem

Accounts payable teams work with invoices, payments, and vendor records
that must agree. Inconsistencies can make reconciliation difficult and
may require additional investigation.

The objective of this project was to create a repeatable process that
flags potential discrepancies for human review rather than relying
entirely on manual checks.

## Objectives

-   Combine invoice, payment, and vendor data.
-   Assess data quality and check data types.
-   Use Power Query to identify potential discrepancies.
-   Consolidate flagged records into an exception report.
-   Classify exceptions by severity.
-   Present exception trends and details in Power BI.

## Tools Used

  -----------------------------------------------------------------------
  Tool                                Purpose
  ----------------------------------- -----------------------------------
  Microsoft Excel                     Source data workbook and initial
                                      data handling

  Power Query                         Data profiling, transformation,
                                      merging, grouping, and exception
                                      detection

  Power Query M                       Custom logic for identifying and
                                      consolidating exceptions

  Power BI                            Interactive dashboard and exception
                                      analysis

  DAX                                 KPI measures used in the dashboard
  -----------------------------------------------------------------------

## Source Data

The solution uses three source tables:

### 1. InvoiceRegister

Contains invoice-level information, including invoice identifiers,
vendor identifiers, invoice dates, due dates, and invoice amounts.

### 2. PaymentRegister

Contains payment-level information, including payment identifiers,
invoice and vendor identifiers, payment dates, amounts paid, payment
references, and payment methods.

### 3. VendorMaster

Contains vendor reference information, including vendor identifiers,
vendor names, categories, payment terms, and vendor status.

The three source queries were retained separately. A separate
`ExceptionReport` query was created for the consolidated output.

## Process and Methodology

1.  Loaded the three source tables into Power Query.
2.  Checked column data types and profiled the data using Column
    Quality, Column Distribution, and Column Profile.
3.  Reviewed missing values and duplicate identifiers without deleting
    records needed for exception checks.
4.  Grouped payment records by invoice to calculate payment counts and
    total amounts paid.
5.  Merged invoice data with payment summaries using `InvoiceID`.
6.  Merged vendor information using `VendorID`.
7.  Applied exception-detection rules using Power Query M.
8.  Combined the flagged records into a single exception table.
9.  Added an exception identifier and a review status to each output
    record.
10. Loaded the resulting report into Power BI for analysis and
    visualization.

## Exception Rules

The Power Query solution was designed to flag the following potential
exceptions:

  -----------------------------------------------------------------------
  Exception type                      What it identifies
  ----------------------------------- -----------------------------------
  Missing Vendor ID                   An invoice with no Vendor ID

  Missing Payment                     An invoice with no matching payment
                                      record

  Multiple Payments                   More than one payment record linked
                                      to an invoice

  Payment Amount Mismatch             The total amount paid differs from
                                      the invoice amount

  Vendor Mismatch                     The Vendor ID on a payment differs
                                      from the Vendor ID on its invoice

  Invalid Payment Date                A payment date occurs before the
                                      invoice date

  Overdue Invoice                     An invoice is past its due date and
                                      remains unpaid or partially paid

  Missing Payment Reference           A payment record has no payment
                                      reference

  Unmatched Payment                   A payment has no corresponding
                                      invoice record
  -----------------------------------------------------------------------

The rules identify records for investigation. A flagged record is not,
by itself, proof of fraud, duplicate payment, or an incorrect
transaction. Human review is required to determine the cause and
appropriate action.

## Power BI Dashboard

The Power BI report provides an overview of the exceptions and a
detailed register for investigation.

### KPI measures

-   Total Exceptions
-   High Severity Exceptions
-   Medium Severity Exceptions
-   Affected Invoices

### Visuals

-   Exceptions by Category
-   Exceptions by Severity
-   Exceptions by Vendor
-   Detailed Exception Register

A Severity slicer allows users to focus on high- or medium-severity
records. A Clear All Slicers button provides a quick way to reset the
report filters.

## Results

The completed dashboard showed the following results for the project
dataset:

  Metric                                Result
  ----------------------------------- --------
  Total exception records                   59
  High-severity exception records           35
  Medium-severity exception records         24
  Affected invoices                         35

**Interpretation:** These figures describe exception records produced by
the rules, not necessarily 59 separate underlying incidents. A single
invoice can trigger more than one rule and therefore appear in more than
one exception category.

## Business Recommendations

1.  **Validate vendor information:** Investigate invoices with missing
    Vendor IDs and strengthen required-field checks in the invoice
    process.
2.  **Reconcile invoices and payments:** Review invoices without
    matching payments and payments without matching invoices.
3.  **Investigate payment differences:** Compare invoice values with
    total payments and confirm whether differences are due to partial
    payments, adjustments, or data issues.
4.  **Review multiple payments:** Examine invoices with multiple linked
    payments to establish whether they are legitimate instalments or
    require further investigation.
5.  **Monitor overdue invoices:** Review outstanding balances on
    invoices past their due dates.
6.  **Improve transaction documentation:** Ensure payment references are
    captured consistently to support traceability and audit review.
7.  **Use severity to prioritize review:** Investigate high-severity
    exceptions as a priority while ensuring medium-severity items are
    also assessed.

## Project Limitations and Review Considerations

-   The report flags potential issues; it does not make final accounting
    decisions.
-   Multiple payments against one invoice are not automatically
    duplicate payments. They may represent valid partial payments.
-   The payment amount comparison uses the total of payments grouped by
    invoice. Business rules may need to be extended to account for
    credit notes, discounts, withholding taxes, foreign exchange, or
    other adjustments if those are present in a real organization.
-   The overdue rule depends on the current date when the query is
    refreshed.
-   Exception records can overlap when one transaction meets multiple
    exception conditions.
-   The current review status is initialized as `Pending Review`; a
    production workflow would need a process for updating and tracking
    review outcomes.


