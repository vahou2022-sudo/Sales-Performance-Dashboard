
# DAX Measures

## Overview

This document contains the six DAX measures used
in the Sales Performance Dashboard.

## 1. Total Revenue

Calculates total sales revenue after discounts.

```dax
Total Revenue =
SUMX(
    Sales,
    Sales[Quantity] *
    Sales[UnitPriceUSD] *
    (1 - Sales[Discount])
)
```

## 2. Total Cost

Calculates the total cost of products sold.

```dax
Total Cost =
SUMX(
    Sales,
    Sales[Quantity] * Sales[UnitCostUSD]
)
```

## 3. Total Profit

Calculates revenue minus product costs.

```dax
Total Profit =
[Total Revenue] - [Total Cost]
```

## 4. Total Orders

Counts the number of unique sales orders.

```dax
Total Orders =
DISTINCTCOUNT(Sales[OrderID])
```

## 5. Profit Margin

Calculates profit as a percentage of revenue.

```dax
Profit Margin =
DIVIDE(
    [Total Profit],
    [Total Revenue],
    0
)
```

## 6. Average Order Value

Calculates the average revenue per order.

```dax
Average Order Value =
DIVIDE(
    [Total Revenue],
    [Total Orders],
    0
)
```

## DAX Functions Used

| Function | Description |
| --- | --- |
| SUMX | Evaluates and sums an expression for each row |
| DISTINCTCOUNT | Counts unique values |
| DIVIDE | Performs safe division |

## KPI Results

| Measure | Result |
| --- | ---: |
| Total Revenue | $243.04K |
| Total Cost | $180.07K |
| Total Profit | $62.97K |
| Total Orders | 1,000 |
| Profit Margin | 25.91% |
| Average Order Value | $243.04 |

The measures dynamically respond to dashboard filters.
