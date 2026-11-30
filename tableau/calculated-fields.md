# Tableau calculated fields

Create these calculated fields after connecting to `data/global_sales.csv`.

**Profit Margin**
```tableau
IF SUM([Sales]) = 0 THEN 0
ELSE SUM([Profit]) / SUM([Sales])
END
```

**Order Count**
```tableau
COUNTD([OrderID])
```

**Sales per Order**
```tableau
SUM([Sales]) / COUNTD([OrderID])
```

**Sales YoY %** (requires a continuous date axis and a prior-year mark)
```tableau
(SUM([Sales]) - LOOKUP(SUM([Sales]), -12))
/ ABS(LOOKUP(SUM([Sales]), -12))
```
Set the table calculation to compute using Month of OrderDate. Hide or label null values where no prior-year mark exists. The sample only covers part of one year, so YoY will be blank until you extend the dataset.

**Loss-Making Order**
```tableau
SUM([Profit]) < 0
```

Aggregate ratios from summed values; do not average row-level margin percentages.
