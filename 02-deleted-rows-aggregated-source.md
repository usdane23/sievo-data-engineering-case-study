# Detecting deleted rows in an aggregated source

| | |
| --- | --- |
| **Customer** | Multinational with restricted transaction data |
| **Period** | June to November 2026 |
| **Role** | Data engineer for this data source |
| **Stack** | Azure Databricks, Spark SQL, Python, Azure Data Factory, cloud-to-cloud extraction |
| **Result** | Deleted rows are flagged on each weekly run, without losing users' classification work |

## Summary

For legal reasons, the customer could only share part of its spend as monthly totals, with no invoice, order or supplier IDs. The totals were recalculated at source, so rows could change or disappear. Our incremental load never removed anything, so old rows stayed in reporting and overstated spend. I built a flag that detects rows that disappear, and rows that come back, while keeping each row's identity.

## Background

The source was two monthly tables, one for invoices and one for purchase orders. Each row was a total for a combination of month, company, material group, cost centre and project.

With no natural ID, I built a key from those dimensions and replaced blanks with a fixed placeholder, so the same combination always gave the same key.

```sql
CONCAT_WS('|',
    month_key,
    COALESCE(company_code,   'UNKNOWN'),
    COALESCE(material_group, 'UNKNOWN'),
    COALESCE(cost_centre,    'UNKNOWN'),
    COALESCE(project_code,   'UNKNOWN')
) AS spend_key
```

The placeholder matters because `CONCAT_WS` skips `NULL` values. Without it, two different combinations could produce the same key.

## My part

I owned the integration: extraction setup, transformation notebooks, six extra measures the customer asked for, scheduling, documentation and handover. Senior colleagues and data architects advised on the update strategy and reviewed the code.

## The problem

The key was unique within each extract, but it wasn't stable over time. If a transaction was reversed or moved to another cost centre, the old combination could vanish from the next extract.

An incremental load adds and updates rows. It doesn't notice that a row is missing. The customer confirmed in writing that this could happen to historical rows.

## Options

| Option | Removes old rows | Keeps row identity | Decision |
| --- | --- | --- | --- |
| Keep the incremental load as it was | No | Yes | Rejected, overstates spend |
| Clear and reload everything | Yes | No | Rejected, loses users' manual classifications |
| Keep the incremental load and flag missing rows | Yes, by exclusion | Yes | **Chosen** |

Users' manual classifications were attached to internal row IDs. A full reload would have created new IDs and lost that work.

## What I did

Each run compares the stored rows with the latest extract, only for the months the extract covers, and writes out the rows whose flag has changed.

```sql
WITH bounds AS (
    SELECT MIN(month_key) AS first_month, MAX(month_key) AS last_month
    FROM latest_extract
),
incoming AS (
    SELECT DISTINCT month_key, spend_key
    FROM latest_extract
),
compared AS (
    SELECT
        stored.month_key,
        stored.spend_key,
        stored.is_deleted AS previous_flag,
        CASE WHEN incoming.spend_key IS NULL THEN 1 ELSE 0 END AS current_flag
    FROM stored_spend AS stored
    CROSS JOIN bounds
    LEFT JOIN incoming
        ON  stored.month_key = incoming.month_key
        AND stored.spend_key = incoming.spend_key
    WHERE stored.month_key BETWEEN bounds.first_month AND bounds.last_month
)
SELECT month_key, spend_key, current_flag AS is_deleted
FROM compared
WHERE previous_flag IS DISTINCT FROM current_flag;
```

### Traps I hit

**Comparing against the wrong layer.** I first compared with the de-duplicated history table. It is maintained with `MERGE`, so it also keeps deleted rows, and the flag would never have fired. The comparison has to use the table that is replaced on every run.

**Flagged rows filtered out.** The pipeline only passed on rows whose data had changed. A deleted row hasn't changed, it's just missing, so the filter dropped it. Flagged rows needed their own condition.

**The flag only moved one way.** While testing, I asked what would happen if a deleted row came back with the same values. It would have stayed hidden for good. I raised it with the reviewer and fixed it in a follow-up change by comparing the previous flag with the new one.

**`NULL` didn't mean deleted.** Older rows outside the extraction window had no flag. The reporting rule had to be "exclude where the flag is 1". A rule like "keep where the flag is 0" would have hidden about 25,000 valid rows.

## Outcome

- The flag runs on both the invoice and purchase order side.
- The first run correctly caught one order row that had really been removed at source.
- I checked ten unflagged rows against the source extract, and all matched.
- Row counts in the reporting database matched the Databricks output exactly.
- Users' classification work was preserved.
- I proposed the case to our data engineering mentoring group as a topic on choosing an update strategy.

## Lessons learned

1. **Ask early whether history can change.** I had confirmed the update strategy, but not the assumption behind it, that keys stay stable. For non-standard sources I now ask the customer directly at the start.
2. **Unique isn't the same as stable.** A key can have no duplicates today and still be wrong to rely on next month.
3. **Know how each table is written.** Whether a layer is replaced or merged decides what you can use it for.
4. **Test the return journey.** If a status can be set, check how it gets cleared.
5. **Define what `NULL` means** before someone writes a filter on it.

## Known limits and next step

- Deletions older than the extraction window aren't detected. This was documented.
- An incomplete extract could make valid rows look deleted. The next safeguard I'd want in place is a row count check that stops the run when the extract is much smaller than expected.

---

*Code is simplified and uses invented names.*
