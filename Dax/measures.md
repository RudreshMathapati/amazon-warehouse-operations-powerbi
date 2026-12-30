# DAX Measures — Amazon Warehouse Operations Audit

All 14 custom DAX measures are organized in a dedicated `_Measures` table across four operational domains.

---

## 1. Inbound & Inventory

### Inbound Shortage $
Calculates the total dollar value of unreceived units from suppliers.
```dax
Inbound Shortage $ =
SUMX(
    Fact_InboundShipments,
    (Fact_InboundShipments[UnitsExpected] - Fact_InboundShipments[UnitsReceived]) * Fact_InboundShipments[UnitCost_USD]
)
```

### Actual Fill Rate %
Measures the percentage of expected inbound units actually received.
```dax
Actual Fill Rate % =
DIVIDE(
    SUM(Fact_InboundShipments[UnitsReceived]),
    SUM(Fact_InboundShipments[UnitsExpected])
)
```

### On-Hand Inventory $
Calculates total daily inventory valuation using product unit cost from `Dim_Product`.
```dax
On-Hand Inventory $ =
SUMX(
    Fact_InventoryDaily,
    Fact_InventoryDaily[UnitsOnHand] * RELATED(Dim_Product[UnitCost_USD])
)
```

### Latest On-Hand $
Returns the most recent inventory valuation in the selected date context (semi-additive balance).
```dax
Latest On-Hand $ =
CALCULATE(
    [On-Hand Inventory $],
    LASTDATE(Dim_Date[FullDate])
)
```

### Unfulfillable $
Calculates the dollar value of damaged or unsellable inventory sitting in fulfillment centers.
```dax
Unfulfillable $ =
SUMX(
    Fact_InventoryDaily,
    Fact_InventoryDaily[UnitsUnfulfillable] * RELATED(Dim_Product[UnitCost_USD])
)
```

---

## 2. Orders & Returns

### Cancellation Rate %
Percentage of total order lines that were cancelled.
```dax
Cancellation Rate % =
DIVIDE(
    CALCULATE(COUNTROWS(Fact_OrderLines), Fact_OrderLines[OrderStatus] = "Cancelled"),
    COUNTROWS(Fact_OrderLines)
)
```

### Lost Revenue (Cancelled)
Net revenue lost from cancelled order lines after discounts.
```dax
Lost Revenue (Cancelled) =
CALCULATE(
    SUMX(
        Fact_OrderLines,
        Fact_OrderLines[QuantityOrdered] * Fact_OrderLines[UnitPrice_USD] - Fact_OrderLines[Discount_USD]
    ),
    Fact_OrderLines[OrderStatus] = "Cancelled"
)
```

### Return Rate %
Percentage of shipped order lines that resulted in a customer return.
```dax
Return Rate % =
DIVIDE(
    COUNTROWS(Fact_Returns),
    CALCULATE(COUNTROWS(Fact_OrderLines), Fact_OrderLines[OrderStatus] = "Shipped")
)
```

### Split Multi-Line Orders %
Percentage of multi-item orders fulfilled across more than one warehouse, driving up shipping costs.
```dax
Split Multi-Line Orders % =
DIVIDE(
    COUNTROWS(
        FILTER(
            VALUES(Fact_OrderLines[OrderID]),
            CALCULATE(DISTINCTCOUNT(Fact_OrderLines[FulfillmentCenterKey])) > 1
        )
    ),
    COUNTROWS(
        FILTER(
            VALUES(Fact_OrderLines[OrderID]),
            CALCULATE(COUNTROWS(Fact_OrderLines)) > 1
        )
    )
)
```

---

## 3. Labor & Safety

### Avg UPH (Units Per Hour)
Tracks warehouse picking/packing speed across shifts and fulfillment centers.
```dax
Avg UPH =
DIVIDE(
    SUM(Fact_LaborProductivity[UnitsProcessed]),
    SUM(Fact_LaborProductivity[HoursWorked])
)
```

### Labor Cost per Unit
Calculates direct labor cost per processed unit, including the 0.5x overtime premium.
```dax
Labor Cost per Unit =
DIVIDE(
    SUMX(
        Fact_LaborProductivity,
        (Fact_LaborProductivity[HoursWorked] + Fact_LaborProductivity[Overtime_Hours] * 0.5) * RELATED(Dim_Employee[HourlyRate_USD])
    ),
    SUM(Fact_LaborProductivity[UnitsProcessed])
)
```

### Safety Incidents per 100 Shifts
Normalizes safety incident frequency across shifts for fair comparison.
```dax
Safety Incidents per 100 Shifts =
DIVIDE(
    SUM(Fact_LaborProductivity[SafetyIncidents]),
    COUNTROWS(Fact_LaborProductivity)
) * 100
```

---

## 4. Dynamic Conditional Formatting

### Return Cell Color
Highlights critical return-sorting errors in red (defective/damaged items restocked) and light red (good items disposed/liquidated).
```dax
Return Cell Color =
VAR _Reason = SELECTEDVALUE(Fact_Returns[ReturnReason])
VAR _Disp = SELECTEDVALUE(Fact_Returns[Disposition])
RETURN
SWITCH(
    TRUE(),
    _Reason IN {"Defective product", "Damaged in warehouse"} && _Disp = "Restock", "#991B1B",
    _Reason IN {"Customer changed mind", "Late delivery", "Wrong item picked"} && _Disp IN {"Dispose", "Liquidate"}, "#FEE2E2",
    "#FFFFFF"
)
```

### Return Font Color
Switches font color to white on dark red alert cells for readability.
```dax
Return Font Color =
VAR _Reason = SELECTEDVALUE(Fact_Returns[ReturnReason])
VAR _Disp = SELECTEDVALUE(Fact_Returns[Disposition])
RETURN
IF(
    _Reason IN {"Defective product", "Damaged in warehouse"} && _Disp = "Restock",
    "#FFFFFF",
    "#111827"
)
```