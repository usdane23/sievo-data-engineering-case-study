# Adding four business units to a live pipeline

| | |
| --- | --- |
| **Customer** | International financial services group |
| **Period** | August to December 2026 |
| **Role** | Data engineer for the extension |
| **Stack** | Azure Data Factory, Azure Databricks, Spark SQL, T-SQL, SAP files over SFTP |
| **Result** | 22 company codes added, customer sign-off received, operational handover accepted |

## Summary

A live SAP integration already served 22 business units. I extended it with four more, covering 22 company codes and just under one million historical invoice lines. Most of the work was explaining the numbers: one unit showed negative spend, and more than a third of the lines had no supplier name.

## Background

The customer extracted the SAP data itself and delivered files every month. Data Factory validated and merged the files, and Databricks transformed them. The existing units were already in use, so the change couldn't disturb them.

## My part

I made the pipeline and transformation changes, validated the historical load, ran the validation workshop with the customer, followed up the open points and completed the handover. Colleagues had built the original integration and reviewed my changes.

## What I did

### 1. Extended the existing pipeline

I added the new units to the existing file dataset, the invoice, payment and supplier merge steps, and the input validation, and added the units to the master data. No new pipeline was needed.

The new units named their payment files differently from the existing ones, so the pipeline had to accept both patterns.

### 2. Caught incomplete data before the workshop

While preparing the validation workshop, I found that two of the four units were incomplete. I had loaded from the original delivery folder, but the customer had put corrected files in another location.

I told the team and the customer, and used the meeting for the open questions instead of presenting numbers I didn't trust. I then reloaded the data and ran the validation properly.

### 3. Traced the negative spend

One unit had negative totals in some years. I broke the spend down by unit, year and document type:

```sql
SELECT
    business_unit,
    document_type,
    COUNT(*) AS line_count,
    SUM(amount) AS net_spend,
    SUM(CASE WHEN amount < 0 THEN amount ELSE 0 END) AS negative_spend,
    SUM(CASE WHEN supplier_name IS NULL THEN 1 ELSE 0 END) AS missing_supplier,
    SUM(CASE WHEN supplier_name IS NULL AND payment_term IS NULL
             THEN 1 ELSE 0 END) AS missing_supplier_and_term
FROM invoice_lines
GROUP BY business_unit, document_type
ORDER BY negative_spend;
```

The negatives came mainly from payment clearing documents, which offset the real invoices. They were genuine accounting entries but not spend. Whether to exclude them was a business decision, so I gave the customer the evidence and asked.

### 4. Found that two issues were one

About 38% of the lines had no supplier name, and many had no payment term. Both fields came from the supplier master data, and 99% of the affected rows were the same. One correction would fix both.

The cause also differed by unit. In one, most of the lines were bank clearings with no supplier to find. In another, they were real suppliers missing from the master data.

### 5. Separated a label question from a spend question

During handover, a reviewer saw that several company codes had a country label that looked wrong. The label came from an old rule based on the first two letters of the code, which no longer held for the new units.

I showed that the reporting classification used the company code and not this label, so the spend was correct. That kept a cosmetic point from blocking the handover.

## Outcome

- Four business units and 22 company codes were added to the live integration.
- The historical load had no duplicates, missing dates or sign mismatches.
- The customer signed off the data validation in October 2026.
- The first scheduled load after the merge ran successfully, and operations accepted the handover in December 2026.

## Lessons learned

1. **Confirm the file location and version in writing.** Checking which delivery was final would have avoided a reload.
2. **Validate before the meeting, with time to spare.** I found the gap the evening before. Starting the checks a few days earlier would have left time to fix it.
3. **Negative spend isn't automatically a bug.** Follow the largest documents back to the source, then decide whether the cause is the code, the data or normal accounting.
4. **Check whether issues overlap.** Two findings on the same rows usually have one cause.
5. **Keep facts and decisions apart.** I explain what the data shows. The customer decides what counts as spend.
6. **Old shortcuts break when scope grows.** A rule based on two letters worked until new codes reused them.

---

*Code is simplified and uses invented names. Figures are rounded.*
