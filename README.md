# MapleCart Retail Analytics Dashboard

## Project Overview
MapleCart Retail Analytics is a Power BI dashboard project focused on analyzing sales performance, profitability, customer behavior, and regional retail trends across Canadian provinces.

## Tools & Technologies
- Microsoft Power BI
- DAX
- Power Query
- Excel
- Star Schema Data Modeling

## Key KPIs
- Total Sales
- Profit Margin
- Return Rate
- Average Order Value
- YoY Growth
- YTD Sales

## Dashboard Pages
1. Executive Overview
2. Regional Analysis
3. Product Insights

## Key Business Insights
- Sales declined by 2.24% YoY
- Premium-priced products generated higher revenue contribution
- Overall profit margin remained very low at 0.47%
- Digital payment users showed higher average order values
- Groceries generated high order volume but lower profitability

## Files Included
- Power BI PBIX file
- Portfolio PDF with screenshots

  
- ## Sample DAX Measures

### Core Sales Measures

#### Total Sales
```DAX
Total Sales =
SUM(Sales_Data_Clean[Net_Sales_CAD])
```

#### Total Profit
```DAX
Total Profit =
SUM(Sales_Data_Clean[Profit_CAD])
```

#### Total Orders
```DAX
Total Orders =
COUNTROWS(Sales_Data_Clean)
```

#### Profit Margin %
```DAX
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0) * 100
```

#### Average Order Value
```DAX
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)
```

#### Total Discount
```DAX
Total Discount =
SUM(Sales_Data_Clean[Discount_Amt_CAD])
```

---

### Returns Measures

#### Total Returns
```DAX
Total Returns =
COUNTROWS(
    FILTER(
        Sales_Data_Clean,
        [Return Status] = "Yes"
    )
)
```

#### Return Rate %
```DAX
Return Rate % =
DIVIDE([Total Returns], [Total Orders], 0) * 100
```

---

### Time Intelligence Measures

#### YTD Sales
```DAX
YTD Sales =
TOTALYTD(
    [Total Sales],
    Date_Table[Date]
)
```

#### Previous Month Sales
```DAX
Previous Month Sales =
CALCULATE(
    [Total Sales],
    PREVIOUSMONTH(Date_Table[Date])
)
```

#### MoM Sales Growth %
```DAX
MoM Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Month Sales],
    [Previous Month Sales],
    0
) * 100
```

#### Previous Year Sales
```DAX
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR(Date_Table[Date])
)
```

#### YoY Sales Growth %
```DAX
YoY Sales Growth % =
DIVIDE(
    [Total Sales] - [Previous Year Sales],
    [Previous Year Sales],
    0
) * 100
```
- Dashboard screenshots
- Star schema model view
