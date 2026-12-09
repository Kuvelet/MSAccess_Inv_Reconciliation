# Inventory Reconciliation

**A Microsoft Access workflow that compares warehouse stock with accounting inventory, shows where quantities differ, and values those differences using supplier cost.**

A warehouse system and an accounting system describe inventory from different perspectives. Warehouse records show where stock is held and how much is available or reserved. Accounting records show quantities on hand alongside customer and supplier orders.

I built an Access database workflow to bring those records into one comparison for the operations team. It consolidates stock across warehouse locations, retains parts found in either system, and produces a part-level view for investigating discrepancies.

## The business problem

The company used a **warehouse management system (WMS)** to track physical stock and **Sage** for accounting inventory. A single part could appear in several warehouse locations, while Sage represented it under one item identifier.

Before the figures could be compared, location-level warehouse records had to be summarized and aligned with the accounting item list. Parts present in only one source also needed to remain visible. Otherwise, the comparison could miss exactly the records that required investigation.

The documented source files were refreshed through daily scheduled imports. Differences could therefore reflect timing, recording, or operational issues; a mismatch was a reason to investigate, not proof that stock had been lost.

## What I built

The workflow produces one comparison organized by part number, with warehouse totals, available and reserved quantities, accounting quantities, supplier cost, and an estimated value for the variance.

A concrete use is reviewing a part that appears in multiple warehouse locations. The crosstab sums those records into warehouse groups, then the comparison places the combined WMS quantity beside Sage's quantity on hand. Staff can inspect the difference while still seeing how the stock is distributed.

| Output | What it helps the user review |
|---|---|
| Warehouse stock totals | Which warehouse groups hold a part |
| Available and reserved quantities | How recorded stock is allocated |
| Accounting quantity on hand and open orders | The financial and order context |
| WMS minus Sage quantity | The direction and size of a discrepancy |
| Quantity difference multiplied by supplier cost | A cost-based value for prioritizing investigation |

The monetary difference is an investigative measure. It is not automatically a realized loss, an accounting adjustment, or an approved write-off.

## How it works

1. **Link the source files.** Access linked tables refer to the WMS and Sage exports. They use the latest available file contents rather than requiring a separate manual import for every analysis.
2. **Consolidate warehouse locations.** A crosstab groups records by part and classifies locations using the documented warehouse-code prefixes. Other locations fall into the main warehouse group.
3. **Build the comparison list.** A union combines identifiers from both sources. This retains parts that would disappear from a comparison limited to matching records.
4. **Join supporting information.** Left joins attach accounting quantities, warehouse totals, an existing trend field, and active supplier cost.
5. **Calculate the differences.** The final query subtracts Sage quantity on hand from WMS total quantity and multiplies the difference by the supplier cost. A company-specific part-number filter sets the product scope.

The output supports review and follow-up. The published queries do not change stock records in either source system.

## Technologies and system design

| Technology or source | Role |
|---|---|
| Microsoft Access | Hosts the linked tables and saved analytical queries |
| Access SQL | Performs crosstab aggregation, identifier union, joins, filtering, and calculations |
| WMS exports | Supply part, location, available, reserved, and total quantities |
| Sage exports | Supply accounting stock and sales/purchase-order quantities |
| Existing cost and trend tables | Add valuation and operational context |

```mermaid
flowchart LR
    W[WMS location records] --> C[Warehouse crosstab]
    S[Sage inventory records] --> U[Combined part list]
    C --> U
    C --> R[Reconciliation query]
    S --> R
    U --> R
    T[Supplier cost and trend data] --> R
    R --> O[Part-level comparison]
```

The union and left joins preserve unmatched identifiers through the comparison. The queries also handle nulls explicitly and display several zero quantities as blanks. This makes the report easier to scan, but an absent value still requires review before it is interpreted as confirmed zero stock or zero cost.

## My contribution

I designed the Access reconciliation workflow, wrote the documented SQL queries, defined the warehouse grouping rules, and combined the quantity comparison with supplier-cost information.

The WMS, Sage, daily source-file imports, and supporting business data were existing inputs. My work connected and interpreted those inputs for the operations team's review.

## Why it matters

The comparison gives staff a focused place to investigate inventory differences. A part with a high cost-based variance can be reviewed alongside its warehouse distribution and order quantities, rather than as an isolated mismatch.

The public material establishes the comparison logic. It does not include result exports or an audit trail that would substantiate a count of discrepancies, recovered inventory value, or time savings.

## Current scope

The repository documents the Access queries and business rules. The original Access database, source exports, saved table links, and supporting cost/trend data are not included.

The workflow reflects daily file updates, not continuous synchronization. Investigation and correction remain human activities. Automated discrepancy alerts were described as a possible extension and are not present in the published implementation.

There is no automated test suite or independently reproducible result set in the repository. The preserved query excerpts also contain naming differences that must be reconciled with the original Access objects before reuse.

## Technical review

The [implementation notes](docs/implementation-notes.md) preserve all three original SQL blocks and explain the key dependencies:

- The warehouse crosstab and location-prefix rules.
- The union of identifiers from both systems.
- The final joined comparison and variance formulas.

The notes identify the published alias and warehouse-label differences, as well as the effect of null handling. They provide a reviewable record of the implementation without presenting the company-specific database as a standalone public application.
