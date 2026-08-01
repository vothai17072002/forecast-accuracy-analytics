# Forecast KPI patterns

The formulas use synthetic object names and illustrate intent only.

```dax
Forecast Bias Qty :=
SUM(FactForecast[ForecastQty]) - SUM(FactForecast[ActualQty])
```

```dax
Weighted MAPE % :=
DIVIDE(
    SUMX(FactForecast, ABS(FactForecast[ForecastQty] - FactForecast[ActualQty])),
    SUM(FactForecast[ActualQty])
)
```

```dax
Process Value Add :=
[Naive Weighted MAPE %] - [Planned Weighted MAPE %]
```

```dax
Accuracy Change MoM :=
[Forecast Accuracy %]
    - CALCULATE([Forecast Accuracy %], DATEADD(DimDate[Date], -1, MONTH))
```
