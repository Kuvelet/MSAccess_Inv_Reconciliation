# Inventory Reconciliation: implementation notes

This reference preserves all three SQL blocks from the original project README, unchanged and in their original order. They document the Access crosstab, the union of identifiers, and the final comparison query.

The repository does not include an Access database file, linked source files, supporting trend/cost tables, or a test harness. See the [README](../README.md) for the business workflow.

## Review notes

- The first query selects `[Suspensia Number]` but groups by `[Part Number]`. The union produces `PartID`, while the final query uses `SUSP`.
- The crosstab uses `Main Total Quantity` for its catch-all warehouse, while the final query refers to `ISC Total Quantity`. The published snippets also mix prefixed and unprefixed query names.
- These aliases and joins need to be reconciled with the saved objects in the original Access database before reuse. The SQL shown here has not been changed to imply an independently tested rebuild.
- Several display fields convert zero to `Null`. Variance calculations use `Nz(..., 0)`, so an absent quantity or cost can be treated as zero; review source completeness before interpreting a financial difference.
- The company-specific part filter and warehouse prefixes are business rules, not general rules for every inventory system.

## Preserved implementation

### 1. Warehouse crosstab

```sql
-- Pivoting the data to categorize quantities by warehouse location
TRANSFORM 
    -- Summing the total quantity for each pivoted column, replacing zero with Null for clarity
    IIf(
        Sum([Stock_WMS_w_Loc].[Total Quantity]) = 0, 
        Null, 
        Sum([Stock_WMS_w_Loc].[Total Quantity])
    ) AS [SumOfTotal Quantity]

-- Main SELECT clause for aggregating and calculating relevant inventory metrics
SELECT 
    -- The unique identifier for each product, ensuring accurate grouping and reporting
    Stock_WMS_w_Loc.[Suspensia Number],

    -- Summing the quantity available across all locations for each part number.
    -- Replaces zero with Null to distinguish between actual zero values and absence of data.
    IIf(
        Sum([Stock_WMS_w_Loc].[Quantity Available]) = 0, 
        Null, 
        Sum([Stock_WMS_w_Loc].[Quantity Available])
    ) AS Quantity_Available,

    -- Summing the quantity reserved for picking, helping to identify the committed stock.
    -- Zero is replaced with Null to highlight only meaningful reserved stock quantities.
    IIf(
        Sum([Stock_WMS_w_Loc].[Quantity Reserved For Picking]) = 0, 
        Null, 
        Sum([Stock_WMS_w_Loc].[Quantity Reserved For Picking])
    ) AS Quantity_Reserved,

    -- Aggregating the total quantity available across all warehouse locations for each part.
    -- Zero values are replaced with Null to avoid cluttering reports with insignificant data.
    IIf(
        Sum([Stock_WMS_w_Loc].[Total Quantity]) = 0, 
        Null, 
        Sum([Stock_WMS_w_Loc].[Total Quantity])
    ) AS Total_Quantity,

    -- Summing the deleted quantity, representing stock that is no longer available or has been written off.
    -- Zero is replaced with Null to focus on meaningful data in the final output.
    IIf(
        Sum([Stock_WMS_w_Loc].[Deleted Quantity]) = 0, 
        Null, 
        Sum([Stock_WMS_w_Loc].[Deleted Quantity])
    ) AS Deleted_Quantity,

    -- Calculating the Immediately Available ISC stock, excluding quantities from key warehouses (GAL, TRH, KTL).
    -- This helps identify the stock specifically available for immediate fulfillment.
    -- The `Nz` function ensures that Null values are treated as zero to avoid calculation errors.
    IIf(
        Sum([Stock_WMS_w_Loc].[Quantity Available]) 
        - Nz(Sum(IIf(Left([Location], 3) = "GAL", [Total Quantity], 0)), 0)
        - Nz(Sum(IIf(Left([Location], 3) = "TRH", [Total Quantity], 0)), 0)
        - Nz(Sum(IIf(Left([Location], 3) = "KTL", [Total Quantity], 0)), 0) = 0,
        Null,
        Sum([Stock_WMS_w_Loc].[Quantity Available]) 
        - Nz(Sum(IIf(Left([Location], 3) = "GAL", [Total Quantity], 0)), 0)
        - Nz(Sum(IIf(Left([Location], 3) = "TRH", [Total Quantity], 0)), 0)
        - Nz(Sum(IIf(Left([Location], 3) = "KTL", [Total Quantity], 0)), 0)
    ) AS [Immediately Available ISC]

-- Specifying the table from which data is being pulled
FROM 
    Stock_WMS_w_Loc

-- Grouping the results by Part Number to ensure aggregated data is calculated for each unique product.
GROUP BY 
    Stock_WMS_w_Loc.[Part Number]

-- Pivoting the data based on the warehouse location.
-- The SWITCH function categorizes warehouse locations based on their code prefix.
PIVOT 
    Switch(
        -- If location starts with 'GAL', categorize it as 'Galaxy Total Quantity'
        Left([Location], 3) = "GAL", "Galaxy Total Quantity",

        -- If location starts with 'TRH', categorize it as 'TRH Total Quantity'
        Left([Location], 3) = "TRH", "TRH Total Quantity",

        -- If location starts with 'KTL', categorize it as 'KTL Total Quantity'
        Left([Location], 3) = "KTL", "KTL Total Quantity",

        -- Any other location is categorized as 'ISC Total Quantity' (catch-all condition)
        True, "Main Total Quantity"
    );
```

### 2. Combined part identifiers

```sql
SELECT CStr([ITEM ID]) AS PartID
FROM Stock_SAGE
UNION SELECT CStr([Part Number]) AS PartID
FROM Stock_WMS_w_Loc_Crosstab;
```

### 3. Inventory comparison

```sql
SELECT DISTINCT 
    [SAGE&WMS_ItemIDs_Combined].SUSP, 

    -- Quantity on Sales Orders from SAGE (null if zero)
    IIf([SUS_Stock_SAGE].[Quantity on Sales Orders] = 0, Null, [SUS_Stock_SAGE].[Quantity on Sales Orders]) AS QSO,

    -- Quantity on Purchase Orders from SAGE (null if zero)
    IIf([SUS_Stock_SAGE].[Quantity on Purchase Orders] = 0, Null, [SUS_Stock_SAGE].[Quantity on Purchase Orders]) AS QPO,

    -- Quantity On Hand from SAGE (null if zero)
    IIf([SUS_Stock_SAGE].[Quantity On Hand] = 0, Null, [SUS_Stock_SAGE].[Quantity On Hand]) AS QOH,

    -- Total Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.Total_Quantity AS WMS,

    -- Reserved Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.Quantity_Reserved AS WMS_Reserv,

    -- Available Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.Quantity_Available AS WMS_QAV,

    -- ISC Total Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.[ISC Total Quantity] AS WMS_ISC,

    -- Galaxy Total Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.[Galaxy Total Quantity] AS GLX,

    -- TRH Total Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.[TRH Total Quantity] AS TRH,

    -- KTL Total Quantity from WMS Crosstab
    SUS_Stock_WMS_w_Loc_Crosstab.[KTL Total Quantity] AS KTL,

    -- Monthly Trend from Trend table
    dbo_Trend.Trend AS Monthly_Trend,

    -- Difference between WMS and SAGE quantities
    Val(Nz(-[Quantity On Hand], 0)) + Val(Nz([Total_Quantity], 0)) AS [WMS-SAGE_Diff],

    -- Financial impact of the WMS-SAGE difference
    Nz([ActiveSupplierCost], 0) * Val(Nz([WMS-SAGE_DIFF], 0)) AS [WMS-SAGE_DIFF_USD],

    -- Active Supplier Cost from the merged cost table
    [05_SUSPENSIA_MERGED_COST].ActiveSupplierCost

FROM 
    [SAGE&WMS_ItemIDs_Combined]
    
    -- Join with SAGE Stock Data
    LEFT JOIN SUS_Stock_SAGE 
        ON [SAGE&WMS_ItemIDs_Combined].SUSP = SUS_Stock_SAGE.[Item ID]

    -- Join with WMS Crosstab Data
    LEFT JOIN SUS_Stock_WMS_w_Loc_Crosstab 
        ON [SAGE&WMS_ItemIDs_Combined].SUSP = SUS_Stock_WMS_w_Loc_Crosstab.[Suspensia Number]

    -- Join with Trend Data
    LEFT JOIN dbo_Trend 
        ON [SAGE&WMS_ItemIDs_Combined].SUSP = dbo_Trend.SUS

    -- Join with Merged Cost Data
    LEFT JOIN 05_SUSPENSIA_MERGED_COST 
        ON [SAGE&WMS_ItemIDs_Combined].SUSP = [05_SUSPENSIA_MERGED_COST].SusCatalog

-- Filtering part numbers based on specific conditions
WHERE 
    [SAGE&WMS_ItemIDs_Combined].SUSP LIKE "x*" 
    AND [SAGE&WMS_ItemIDs_Combined].SUSP NOT LIKE "*bx*" 
    AND [SAGE&WMS_ItemIDs_Combined].SUSP NOT LIKE "*bg*"

-- Sorting the final result by part number
ORDER BY 
    [SAGE&WMS_ItemIDs_Combined].SUSP;
```
