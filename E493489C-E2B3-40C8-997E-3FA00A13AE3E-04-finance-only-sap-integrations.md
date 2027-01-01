# Two finance-only SAP integrations

| | |
| --- | --- |
| **Customer** | European retail group |
| **Period** | November to December 2026 |
| **Role** | Data engineer for both data sources |
| **Stack** | Azure Databricks, Spark SQL, JSON configuration, Azure Data Factory, SAP ECC |
| **Result** | Both sources built and scheduled weekly; the first is accepted into operations |

## Summary

Two companies in the same group needed their SAP data in one spend solution. Only indirect spend was in scope, so there were no purchase orders or materials to load. I built both on a shared SAP template, kept the differences in configuration, and added a way to separate internal group spend from external spend.

## Background

The standard SAP template expects finance, purchasing and material data. These sources delivered finance data only. The customer ran the extractions, because its IT policy didn't give us access to the source systems.

## My part

I was the data engineer for both sources: scoping questions, configuration, transformation changes, loading, validation, scheduling and documentation. I also ran the validation session for the first source with the customer. A senior colleague had built the group's first source, and I reused parts of that design. He also reviewed the first integration.

## What I did

### 1. Turned the scope into configuration

I didn't copy the template and delete parts of it. Each source has a small configuration file that lists only what differs from the shared setup.

```json
{
  "template": "shared_sap_ecc",
  "exclude_tables": ["purchase_orders", "materials", "plants"],
  "extra_tables": {
    "trading_partners": { "primary_key": ["partner_id"] }
  },
  "languages": ["E", "D"],
  "custom_transformations": ["trading_partner"]
}
```

The next engineer can see in one short file how a source differs from the standard.

### 2. Made internal spend visible

Part of the spend was between companies in the same group. Mixed in with external suppliers, it distorts any supplier analysis.

SAP stores a trading partner on finance lines (`BSEG-VBUND`), with names in table `T880`. I loaded the partner names and carried the code through to the finance lines, so users can separate internal from external spend.

Partner names came in several languages and were sometimes blank. I kept one row per partner with a fixed order of preference:

```sql
WITH ranked AS (
    SELECT
        partner_id,
        COALESCE(name_1, name_2) AS partner_name,
        ROW_NUMBER() OVER (
            PARTITION BY partner_id
            ORDER BY
                CASE WHEN COALESCE(name_1, name_2) IS NULL THEN 1 ELSE 0 END,
                CASE language WHEN 'E' THEN 1 WHEN 'D' THEN 2 ELSE 3 END,
                LENGTH(COALESCE(name_1, name_2)) DESC,
                COALESCE(name_1, name_2)
        ) AS row_rank
    FROM trading_partners
)
SELECT partner_id, partner_name
FROM ranked
WHERE row_rank = 1;
```

Without this step, a partner with names in two languages would match each finance line twice and double the spend.

### 3. Handled shared code carefully

The trading partner change touched a notebook used by other sources. I checked which sources used it, described the effect in the pull request and asked the reviewer to look at that part closely.

### 4. Checked assumptions the second time

The second source looked the same as the first, but it wasn't:

| Area | First source | Second source |
| --- | --- | --- |
| Trading partner key | Partner code only | Client and partner code |
| Languages | English, German | English, German, French |
| Employee supplier groups | One set of codes | A different set |
| Cleared items table | Template key | Shorter key needed |

Employee records sit in the supplier master, so the group codes decide which names are masked. Copying them from the first source would have been a privacy risk.

### 5. Set up weekly loads

Both sources run weekly in Data Factory. The list of expected files is limited to what each customer system really delivers, so a missing file stops the run and an irrelevant one doesn't.

## Outcome

- Both integrations were built, merged and scheduled weekly.
- Operations accepted the first source in December 2026.
- The second took about a week to integrate once its files were available. It reused the configuration approach and partner logic from the first.
- Account and supplier coverage were 100% in the first source's validation.
- Based on both projects, I suggested improvements to the team: an access checklist before extraction calls, tracing a few invoices the customer recognises, and agreeing exclusions in writing before sign-off.

The second source's customer validation was still open at the end of December 2026.

## Lessons learned

1. **Small configuration beats copied code.** It makes differences visible and the next source faster.
2. **"Same system, same group" doesn't mean the same data.** Keys, languages and supplier groups all differed.
3. **Write scope down precisely.** I first recorded the scope as operating costs only. It also included capital expenditure, which came out in a later call.
4. **Access can take longer than engineering.** Getting the data out took months, so access should be tested before the extraction call.
5. **Every lookup table needs one row per key.** Check it before joining, not after the totals look high.

---

*Code is simplified and uses invented names.*
