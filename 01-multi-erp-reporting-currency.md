# One reporting currency across 14 SAP systems

| | |
| --- | --- |
| **Customer** | International industrial group |
| **Period** | April to September 2026 |
| **Role** | Data engineer in a team of several engineers |
| **Stack** | Azure Databricks, Spark SQL, Azure Data Factory, SAP R/3 and S/4HANA |
| **Result** | All 14 data sources accepted into operations |

## Summary

The customer ran 14 separate SAP systems and wanted to see spend in the group currency already held in SAP. Some systems didn't fill in the group currency fields. I built a fallback that always keeps the amount and its currency code together, then set up the scheduled loads for all 14 sources and led the operational handover.

## Background

Each country or plant had its own SAP system. A shared set of transformation notebooks converted them all into one common data model, so a change to a shared notebook affected every source that used it.

SAP finance documents can hold the same amount in several currencies:

| Meaning | Amount field | Currency field |
| --- | --- | --- |
| Company code (local) currency | `BSEG-DMBTR` | `BKPF-HWAER` |
| Second local currency, used here as group currency | `BSEG-DMBE2` | `BKPF-HWAE2` |

## My part

- Implemented the group currency change in the shared transformation
- Built and fixed transformations for individual sources
- Created the scheduled triggers for all 14 sources
- Coordinated the documentation across the team and led the handover session

Other engineers built several of the sources.

## The problem

After the first version, I profiled the group currency fields per source. One system had no values at all, and three others were mostly empty. For those rows the local amount was there, but the group amount was zero or missing.

Reporting the field as it was would have shown those entities with almost no spend, and no pipeline would have failed.

## What I did

### 1. Confirmed the gap before coding around it

I measured how often the fields were filled in each source, collected examples, raised it with the project team and prepared questions for the customer's SAP team. The likely explanation was that those company codes didn't maintain a second currency in SAP.

### 2. Added a fallback that keeps amount and currency together

The main risk is taking the amount from one field and the currency code from another. Both must switch on the same condition.

```sql
SELECT
    document_id,
    CASE WHEN debit_credit = 'H' THEN -1 ELSE 1 END
      * ABS(
          CASE
            WHEN NULLIF(TRIM(group_currency), '') IS NOT NULL THEN group_amount
            ELSE local_amount
          END
        ) AS reporting_amount,
    COALESCE(NULLIF(TRIM(group_currency), ''), local_currency) AS reporting_currency
FROM finance_document_lines;
```

The production version also applied SAP's currency multipliers, joined on the currency that was actually chosen. Some currencies are stored without the usual two decimals, so joining on the wrong code would scale the amount incorrectly.

### 3. Simplified the design

My first version put the group amount in new custom columns. After I checked the target with the project manager, we mapped it to the existing reporting currency field instead. That removed custom columns that someone would have had to maintain.

### 4. Fixed a load failure in one source

One source failed on a `NOT NULL` constraint. Some technical timestamp fields contained the text `false`, which became `NULL` when cast. Because `GREATEST` was combining several timestamps, I made each input safe and added a fallback.

### 5. Automated the loads

I created 14 Data Factory triggers with:

- starts staggered by 30 minutes, so the sources didn't all run at once
- four retries an hour apart, to absorb late extractions
- input file validation switched on, so a run stops if files are missing

## Outcome

- The group currency logic works for entities with and without a second SAP currency.
- All 14 sources were given automated, staggered loads with retries.
- Operations accepted the full handover of 14 sources in September 2026.
- During the work I documented a separate KPI gap: consignment invoices carry no purchase order reference, so PO coverage looked too low. I wrote up the agreed logic and scope, and passed it to the operations team to implement.

## Lessons learned

1. **Profile a field in every source before using it.** A standard SAP field can exist everywhere and still be empty in some systems.
2. **An amount and its currency are one value.** Any fallback has to move both.
3. **A fallback has a cost.** Rows that fall back are in local currency, so they must be converted before they are added to group currency totals.
4. **Confirm the target field first.** Asking earlier where the value should end up would have saved a rebuild.
5. **Shared code needs wider testing.** A fix for one source runs for all of them.

## What I would add next

A check that runs on every load and reports, per source, both missing currency codes and rows where the code is filled but the amount is zero:

```sql
SELECT
    source_system,
    COUNT(*) AS line_count,
    SUM(CASE WHEN NULLIF(TRIM(group_currency), '') IS NULL
             THEN 1 ELSE 0 END) AS missing_currency_code,
    SUM(CASE WHEN NULLIF(TRIM(group_currency), '') IS NOT NULL
              AND COALESCE(group_amount, 0) = 0
              AND local_amount <> 0
             THEN 1 ELSE 0 END) AS code_without_amount
FROM finance_document_lines
GROUP BY source_system;
```

---

*Code is simplified and uses invented names.*
