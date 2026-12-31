[Measure]	[Formula]
Total Revenue	SUM(Fact_Sales[NetAmount])

Total Gross Sales	SUM(Fact_Sales[GrossAmount])
Total Discount Given	SUM(Fact_Sales[DiscountAmount])
Total Quantity Sold	SUM(Fact_Sales[Quantity])
Total Transactions	DISTINCTCOUNT(Fact_Sales[TransactionID])
Total Line Items	COUNTROWS(Fact_Sales)
Average Order Value	
DIVIDE([Total Revenue], [Total Transactions])
Average Selling Price	
DIVIDE([Total Revenue], [Total Quantity Sold])
Average Basket Size (Items)	
DIVIDE([Total Line Items], [Total Transactions])
Revenue per Store	
DIVIDE([Total Revenue], DISTINCTCOUNT(Fact_Sales[StoreKey]))
Revenue per Customer	DIVIDE ( CALCULATE ( [Total Revenue], KEEPFILTERS ( Fact_Sales[CustomerKey] <> 0 ) ), [Total Customers] )
Discount Rate %	
DIVIDE([Total Discount Given], [Total Gross Sales])
In-Store Revenue	
CALCULATE([Total Revenue], Dim_Customer[PreferredChannel] = "In-Store")
Online Revenue (App+Web)	
CALCULATE([Total Revenue],
    Dim_Customer[PreferredChannel] IN {"Mobile App", "Website"})
Weekend Revenue	
CALCULATE([Total Revenue], Dim_Date[IsWeekend] = TRUE)
Weekday Revenue	
CALCULATE([Total Revenue], Dim_Date[IsWeekend] = FALSE)
Ramadan Revenue	
CALCULATE([Total Revenue], Dim_Date[IsRamadan] = TRUE)
Holiday Season Revenue	
CALCULATE([Total Revenue], Dim_Date[IsHolidaySeason] = TRUE)
Revenue Rank by Store	
RANKX(ALL(Dim_Store[StoreName]), [Total Revenue], , DESC)
% of Total Revenue	
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(Dim_Store)))
Revenue Contribution by Department	
DIVIDE([Total Revenue], CALCULATE([Total Revenue], ALL(Dim_Product[Department])))
Total COGS	SUM(Fact_Sales[COGS])
Total Profit	SUM(Fact_Sales[ProfitAmount])
Gross Margin %	
DIVIDE([Total Profit], [Total Revenue])
Markup %	
DIVIDE([Total Profit], [Total COGS])
Profit per Transaction	
DIVIDE([Total Profit], [Total Transactions])
Profit per Unit	
DIVIDE([Total Profit], [Total Quantity Sold])
Profit per Store	
DIVIDE([Total Profit], DISTINCTCOUNT(Fact_Sales[StoreKey]))
Electronics Profit	
CALCULATE([Total Profit], Dim_Product[Department] = "Electronics")
Fashion Profit	
CALCULATE([Total Profit], Dim_Product[Department] = "Fashion")
Grocery Profit	
CALCULATE([Total Profit], Dim_Product[Department] = "Grocery")
High Margin Sales (>40%)	
CALCULATE([Total Revenue],
    FILTER(Fact_Sales, DIVIDE(Fact_Sales[ProfitAmount], Fact_Sales[NetAmount]) > 0.4))
Low Margin Sales (<15%)	
CALCULATE([Total Revenue],
    FILTER(Fact_Sales, DIVIDE(Fact_Sales[ProfitAmount], Fact_Sales[NetAmount]) < 0.15))
Profit Rank by Product	
RANKX(ALL(Dim_Product[ProductName]), [Total Profit], , DESC)
Contribution Margin	
[Total Revenue] - [Total COGS]
VAR FixedCosts = 50000000  
AR ContributionMarginPerUnit = DIVIDE([Total Profit], [Total Quantity Sold])
RETURN
DIVIDE(FixedCosts, ContributionMarginPerUnit, 0)
Revenue PY (Prior Year)	
CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Dim_Date[Date]))
Revenue YoY Growth %	
DIVIDE([Total Revenue] - [Revenue PY (Prior Year)] , [Revenue PY (Prior Year)])
Revenue PM (Prior Month)	
CALCULATE([Total Revenue], DATEADD(Dim_Date[Date], -1, MONTH))
Revenue PQ (Prior Quarter)	
CALCULATE([Total Revenue], DATEADD(Dim_Date[Date], -1, QUARTER))
Revenue YTD	
TOTALYTD([Total Revenue], Dim_Date[Date])
Revenue QTD	
TOTALQTD([Total Revenue], Dim_Date[Date])
Revenue MTD	
TOTALMTD([Total Revenue], Dim_Date[Date])
Revenue YTD PY	
CALCULATE([Revenue YTD], SAMEPERIODLASTYEAR(Dim_Date[Date]))
Revenue YTD Growth %	
DIVIDE([Revenue YTD] - [Revenue YTD PY], [Revenue YTD PY])
Rolling 3-Month Revenue	
CALCULATE([Total Revenue],
    DATESINPERIOD(Dim_Date[Date], MAX(Dim_Date[Date]), -3, MONTH))

Rolling 12-Month Revenue	
CALCULATE([Total Revenue],
    DATESINPERIOD(Dim_Date[Date], MAX(Dim_Date[Date]), -12, MONTH))
Revenue Last 7 Days	
CALCULATE([Total Revenue],
    DATESINPERIOD(Dim_Date[Date], MAX(Dim_Date[Date]), -7, DAY))
Revenue Last 30 Days	
CALCULATE([Total Revenue],
    DATESINPERIOD(Dim_Date[Date], MAX(Dim_Date[Date]), -30, DAY))
Profit YoY Growth %	
VAR CurrProfit = [Total Profit]
VAR PrevProfit = CALCULATE([Total Profit], SAMEPERIODLASTYEAR(Dim_Date[Date]))
RETURN DIVIDE(CurrProfit - PrevProfit, PrevProfit)
Transactions YoY Growth %	
VAR Curr = [Total Transactions]
VAR Prev = CALCULATE([Total Transactions], SAMEPERIODLASTYEAR(Dim_Date[Date]))
RETURN DIVIDE(Curr - Prev, Prev)
Same Store Sales Growth %	
VAR StoresActiveBothPeriods =
    FILTER(
        VALUES(Dim_Store[StoreKey]),
        CALCULATE([Total Transactions]) > 0 &&
        CALCULATE([Total Transactions], SAMEPERIODLASTYEAR(Dim_Date[Date])) > 0
    )
VAR CurrRevComparable = CALCULATE([Total Revenue], StoresActiveBothPeriods)
VAR PrevRevComparable = CALCULATE([Total Revenue], StoresActiveBothPeriods, SAMEPERIODLASTYEAR(Dim_Date[Date]))
RETURN DIVIDE(CurrRevComparable - PrevRevComparable, PrevRevComparable)
Days with Sales	
CALCULATE(DISTINCTCOUNT(Fact_Sales[DateKey]))
Average Daily Revenue	
DIVIDE([Total Revenue], [Days with Sales])
Best Day Revenue	
MAXX(VALUES(Dim_Date[Date]), [Total Revenue])
Cumulative Revenue (Running Total)	
CALCULATE([Total Revenue],
    FILTER(ALLSELECTED(Dim_Date[Date]), Dim_Date[Date] <= MAX(Dim_Date[Date])))
Total Customers	CALCULATE ( DISTINCTCOUNT ( Fact_Sales[CustomerKey] ), KEEPFILTERS ( Fact_Sales[CustomerKey] <> 0 ) )
Guest Checkout Transactions	
CALCULATE([Total Transactions], Fact_Sales[CustomerKey] = 0)
Guest Checkout %	
DIVIDE([Guest Checkout Transactions], [Total Transactions])
Repeat Customers	COUNTROWS ( FILTER ( VALUES ( Dim_Customer[CustomerKey] ), Dim_Customer[CustomerKey] <> 0 && CALCULATE ( DISTINCTCOUNT ( Fact_Sales[TransactionID] ) ) > 1 ) )
Repeat Rate	
DIVIDE([Repeat Customers], [Total Customers])
CLV	[Revenue per Customer]
Purchase Frequency	DIVIDE ( CALCULATE ( [Total Transactions], KEEPFILTERS ( Fact_Sales[CustomerKey] <> 0 ) ), [Total Customers] )
Platinum Tier Revenue	
CALCULATE([Total Revenue], Dim_Customer[MembershipTier] = "Platinum")
Gold Tier Revenue	
CALCULATE([Total Revenue], Dim_Customer[MembershipTier] = "Gold")
Silver Tier Revenue	
CALCULATE([Total Revenue], Dim_Customer[MembershipTier] = "Silver")
Bronze Tier Revenue	
CALCULATE([Total Revenue], Dim_Customer[MembershipTier] = "Bronze")
Qatari Customer Revenue	
CALCULATE([Total Revenue], Dim_Customer[Nationality] = "Qatari")
Average Age of Customers	
CALCULATE(AVERAGE(Dim_Customer[BirthYear]))
Total Products Sold (Distinct)	DISTINCTCOUNT(Fact_Sales[ProductKey])
Total Active SKUs	
CALCULATE(DISTINCTCOUNT(Dim_Product[ProductKey]), Dim_Product[Status] = "Active")
Best Selling Product (Qty)	
CALCULATE([Total Quantity Sold],
    TOPN(1, VALUES(Dim_Product[ProductName]), [Total Quantity Sold], DESC))
Top Product Revenue Rank	
RANKX(ALL(Dim_Product[ProductName]), [Total Revenue], , DESC)
Top 10 Products Revenue %	
VAR ProdTable = ADDCOLUMNS(VALUES(Dim_Product[ProductKey]), "PRev", [Total Revenue])
VAR Top10 = TOPN(10, ProdTable, [PRev])
RETURN DIVIDE(SUMX(Top10, [PRev]), [Total Revenue])
Electronics Revenue	
CALCULATE([Total Revenue], Dim_Product[Department] = "Electronics")
Fashion Revenue	
CALCULATE([Total Revenue], Dim_Product[Department] = "Fashion")
Grocery Revenue	
CALCULATE([Total Revenue], Dim_Product[Department] = "Grocery")
Electronics Revenue Share %	
DIVIDE([Electronics Revenue], [Total Revenue])
Fashion Revenue Share %	
DIVIDE([Fashion Revenue], [Total Revenue])
Grocery Revenue Share %	
DIVIDE([Grocery Revenue], [Total Revenue])
Slow Moving Products (Below Avg Qty)	
VAR AvgQty = AVERAGEX(VALUES(Dim_Product[ProductKey]), [Total Quantity Sold])
RETURN
    COUNTROWS(FILTER(VALUES(Dim_Product[ProductKey]), [Total Quantity Sold] < AvgQty))
New Product Revenue (Launched This Year)	VAR _K = CALCULATE ( MAX ( Fact_Sales[DateKey] ), REMOVEFILTERS () )
RETURN CALCULATE ( [Total Revenue], Dim_Product[LaunchYear] = INT ( _K / 10000 ) )
Discontinued Product Revenue	
CALCULATE([Total Revenue], Dim_Product[Status] = "Discontinued")
Active Stores	DISTINCTCOUNT(Dim_Store[StoreKey])
Top Store	
CALCULATE(
    SELECTEDVALUE(Dim_Store[StoreName]),
    TOPN(1, ALL(Dim_Store[StoreName]), [Total Revenue], DESC)
)
Store Rank (Revenue)	
RANKX(ALL(Dim_Store), [Total Revenue], , DESC)
Store Rank (Profit)	
RANKX(ALL(Dim_Store[StoreName]), [Total Profit], , DESC)
Store Transaction Share %	
DIVIDE([Total Transactions], CALCULATE([Total Transactions], ALL(Dim_Store)))
Avg Revenue/Store	
AVERAGEX(VALUES(Dim_Store[StoreKey]), [Total Revenue])
Stores Above Average Revenue	
VAR AvgRev = [Avg Revenue/Store]
RETURN COUNTROWS(FILTER(VALUES(Dim_Store[StoreKey]), [Total Revenue] > AvgRev))
Underperforming Stores (Below 80% of Avg)	
VAR AvgRev = [Avg Revenue/Store]
RETURN COUNTROWS(FILTER(VALUES(Dim_Store[StoreKey]), [Total Revenue] < AvgRev * 0.8))
New Stores Revenue (Opened Last 12 Months)	VAR _K = CALCULATE ( MAX ( Fact_Sales[DateKey] ), REMOVEFILTERS () )
VAR _AsOf = DATE ( INT ( _K / 10000 ), INT ( MOD ( _K, 10000 ) / 100 ), MOD ( _K, 100 ) )
RETURN CALCULATE ( [Total Revenue], FILTER ( Dim_Store, Dim_Store[OpenDate] <= _AsOf && DATEDIFF ( Dim_Store[OpenDate], _AsOf, MONTH ) <= 12 ) )
Revenue with Promotion	
CALCULATE([Total Revenue], Fact_Sales[PromotionKey] <> 0)
Revenue without Promotion	
CALCULATE([Total Revenue], Fact_Sales[PromotionKey] = 0)
Promotion Penetration %	
DIVIDE(
    CALCULATE([Total Transactions], Fact_Sales[PromotionKey] <> 0),
    [Total Transactions]
)
Total Active Promotions	
CALCULATE(DISTINCTCOUNT(Dim_Promotion[PromotionKey]), Dim_Promotion[PromotionKey] <> 0)
Average Discount % per Promo	
CALCULATE(AVERAGE(Dim_Promotion[DiscountPercent]), Dim_Promotion[PromotionKey] <> 0)
Best Performing Promotion (Revenue)	
CALCULATE(
    SELECTEDVALUE(Dim_Promotion[PromotionName]),
    TOPN(1, FILTER(ALL(Dim_Promotion[PromotionName]), TRUE), [Revenue with Promotion], DESC)
)
Ramadan Promo Revenue	
CALCULATE([Total Revenue], Dim_Promotion[PromotionType] = "Ramadan Special")
National Day Promo Revenue	
CALCULATE([Total Revenue], Dim_Promotion[PromotionType] = "National Day Special")
Incremental Revenue from Promotions	
VAR AvgOrderNoPromo = DIVIDE([Revenue without Promotion],
    CALCULATE([Total Transactions], Fact_Sales[PromotionKey] = 0))
VAR PromoTxns = CALCULATE([Total Transactions], Fact_Sales[PromotionKey] <> 0)
RETURN [Revenue with Promotion] - (AvgOrderNoPromo * PromoTxns)
Promo Profit Impact %	
VAR ProfitWithPromo = CALCULATE([Total Profit], Fact_Sales[PromotionKey] <> 0)
VAR ProfitNoPromo = CALCULATE([Total Profit], Fact_Sales[PromotionKey] = 0)
RETURN DIVIDE(ProfitWithPromo - ProfitNoPromo, ProfitNoPromo)
Total Returns (Count)	COUNTROWS(Fact_Returns)
Total Refund Amount	SUM(Fact_Returns[RefundAmount])
Return Rate % (by Line Items)	
DIVIDE([Total Returns (Count)], [Total Line Items])
Return Rate % (by Value)	
DIVIDE([Total Refund Amount], [Total Revenue])
Net Revenue After Returns	
[Total Revenue] - [Total Refund Amount]
Fashion Return Rate %	
VAR FashionReturns =
    CALCULATE([Total Returns (Count)], Dim_Product[Department] = "Fashion")
VAR FashionLines =
    CALCULATE([Total Line Items], Dim_Product[Department] = "Fashion")
RETURN DIVIDE(FashionReturns, FashionLines)
Top Return Reason	
CALCULATE(
    SELECTEDVALUE(Fact_Returns[ReturnReason]),
    TOPN(1, ALL(Fact_Returns[ReturnReason]),
        CALCULATE(COUNTROWS(Fact_Returns)), DESC)
)
Returns by Defective Product %	
DIVIDE(
    CALCULATE([Total Returns (Count)], Fact_Returns[ReturnReason] = "Defective Product"),
    [Total Returns (Count)]
)
Store with Highest Return Rate	
CALCULATE(
    SELECTEDVALUE(Dim_Store[StoreName]),
    TOPN(1, ALL(Dim_Store[StoreName]), [Total Returns (Count)], DESC)
)
Total Stock on Hand	VAR _S = [Latest Snapshot Key]
RETURN CALCULATE ( SUM ( Fact_Inventory[StockOnHand] ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ) )
Total Inventory Value	VAR _S = [Latest Snapshot Key]
RETURN CALCULATE ( SUM ( Fact_Inventory[InventoryValue] ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ) )
Total Units Received	SUM(Fact_Inventory[UnitsReceived])
Low Stock Items (Count)	VAR _S = [Latest Snapshot Key]
RETURN CALCULATE ( DISTINCTCOUNT ( Fact_Inventory[ProductKey] ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ), KEEPFILTERS ( Fact_Inventory[IsLowStock] = TRUE () ) )
Low Stock Rate %	VAR _S = [Latest Snapshot Key]
RETURN CALCULATE ( DIVIDE ( CALCULATE ( COUNTROWS ( Fact_Inventory ), KEEPFILTERS ( Fact_Inventory[IsLowStock] = TRUE () ) ), COUNTROWS ( Fact_Inventory ) ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ) )
Average Stock per Product	VAR _S = [Latest Snapshot Key]
RETURN CALCULATE ( AVERAGE ( Fact_Inventory[StockOnHand] ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ) )
Sell-Through Rate %	VAR _S = [Latest Snapshot Key]
VAR _Sold = CALCULATE ( SUM ( Fact_Inventory[UnitsSoldEstimate] ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ) )
RETURN DIVIDE ( _Sold, _Sold + [Total Stock on Hand] )
Out of Stock Risk Products	VAR _S = [Latest Snapshot Key]
RETURN CALCULATE ( DISTINCTCOUNT ( Fact_Inventory[ProductKey] ), REMOVEFILTERS ( Dim_Date ), KEEPFILTERS ( Fact_Inventory[DateKey] = _S ), KEEPFILTERS ( Fact_Inventory[StockOnHand] = 0 ) )
Inventory Value by Department	
CALCULATE([Total Inventory Value], ALLEXCEPT(Dim_Product, Dim_Product[Department]))
Total Active Employees	CALCULATE ( DISTINCTCOUNT ( Dim_Employee[EmployeeKey] ), Dim_Employee[IsActive] = TRUE, USERELATIONSHIP ( Dim_Employee[StoreKey], Dim_Store[StoreKey] ) )
Revenue per Employee	
DIVIDE([Total Revenue], DISTINCTCOUNT(Fact_Sales[EmployeeKey]))
Top Performing Employee (Revenue)	
CALCULATE(
    SELECTEDVALUE(Dim_Employee[EmployeeName]),
    TOPN(1, ALL(Dim_Employee[EmployeeName]), [Total Revenue], DESC)
)
Employee Sales Rank	
RANKX(ALL(Dim_Employee[EmployeeName]), [Total Revenue], , DESC)
Transactions per Employee	
DIVIDE([Total Transactions], DISTINCTCOUNT(Fact_Sales[EmployeeKey]))
Average Basket Value per Employee	
DIVIDE([Total Revenue], [Total Transactions])
Electronics Dept Employee Revenue	
CALCULATE([Total Revenue], Dim_Employee[Department] = "Electronics")
Store Manager Count	
CALCULATE(DISTINCTCOUNT(Dim_Employee[EmployeeKey]), Dim_Employee[JobRole] = "Store Manager")
Cash Payment Revenue	
CALCULATE([Total Revenue], Dim_PaymentMethod[PaymentCategory] = "Cash")
Card Payment Revenue	
CALCULATE([Total Revenue], Dim_PaymentMethod[PaymentCategory] = "Card")
Digital Wallet Revenue	
CALCULATE([Total Revenue], Dim_PaymentMethod[PaymentCategory] = "Digital Wallet")
Cashless Transaction Rate %	
DIVIDE(
    CALCULATE([Total Transactions], Dim_PaymentMethod[PaymentCategory] <> "Cash"),
    [Total Transactions]
)
Most Used Payment Method	
CALCULATE(
    SELECTEDVALUE(Dim_PaymentMethod[PaymentMethod]),
    TOPN(1, ALL(Dim_PaymentMethod[PaymentMethod]), [Total Transactions], DESC)
)
Installment Plan Revenue	
CALCULATE([Total Revenue], Dim_PaymentMethod[PaymentMethod] = "Installment Plan")
KPI Revenue Target	VAR _Y = MAX ( Dim_Date[Year] )
VAR _Annual = SWITCH ( _Y, 2025, 500000000 )
VAR _Days = CALCULATE ( COUNTROWS ( Dim_Date ), KEEPFILTERS ( Dim_Date[Year] = _Y ) )
VAR _YearDays = CALCULATE ( COUNTROWS ( Dim_Date ), ALL ( Dim_Date ), Dim_Date[Year] = _Y )
RETURN IF ( NOT ( ISCROSSFILTERED ( Dim_Store ) || ISCROSSFILTERED ( Dim_Product ) ), _Annual * DIVIDE ( _Days, _YearDays ) )
Revenue vs Target %	VAR _Y = MAX ( Dim_Date[Year] )
VAR _Rev = CALCULATE ( [Total Revenue], KEEPFILTERS ( Dim_Date[Year] = _Y ) )
RETURN DIVIDE ( _Rev, [KPI Revenue Target] )
KPI Status Icon	
VAR Achievement = [Revenue vs Target %]
RETURN
    SWITCH(TRUE(),
        Achievement >= 1, "🟢",
        Achievement >= 0.85, "🟡",
        "🔴"
    )
Profit Margin Target %	0.30
Margin vs Target	
[Gross Margin %] - [Profit Margin Target %]
YTD vs Annual Target Pace %	VAR _K = CALCULATE ( MAX ( Fact_Sales[DateKey] ), REMOVEFILTERS () )
VAR _AsOf = DATE ( INT ( _K / 10000 ), INT ( MOD ( _K, 10000 ) / 100 ), MOD ( _K, 100 ) )
VAR _Pace = DIVIDE ( DATEDIFF ( DATE ( YEAR ( _AsOf ), 1, 1 ), _AsOf, DAY ) + 1, 365 )
RETURN DIVIDE ( [Revenue YTD], [KPI Revenue Target] ) - _Pace
Overall Health Score	
VAR RevScore = MIN([Revenue vs Target %], 1) * 40
VAR MarginScore = MIN(DIVIDE([Gross Margin %], 0.35), 1) * 30
VAR ReturnScore = (1 - MIN([Return Rate % (by Value)] / 0.1, 1)) * 30
RETURN RevScore + MarginScore + ReturnScore
Total Measures Count Check	1
Active Customers	CALCULATE ( [Total Customers], Dim_Customer[IsActive] = TRUE )
New Customers (First Purchase in Period)	COUNTROWS ( FILTER ( VALUES ( Dim_Customer[CustomerKey] ), Dim_Customer[CustomerKey] <> 0 && CALCULATE ( MIN ( Fact_Sales[DateKey] ), ALL ( Dim_Date ) ) = CALCULATE ( MIN ( Fact_Sales[DateKey] ) ) ) )
Expat Customer Revenue	
CALCULATE([Total Revenue], Dim_Customer[Nationality] <> "Qatari")
Average Revenue per Loyal Customer	
CALCULATE([CLV],
    Dim_Customer[MembershipTier] IN {"Gold", "Platinum"})
Top 20% Share	VAR _C = ADDCOLUMNS ( CALCULATETABLE ( VALUES ( Fact_Sales[CustomerKey] ), KEEPFILTERS ( Fact_Sales[CustomerKey] <> 0 ) ), "@R", [Total Revenue] )
VAR _N = ROUNDUP ( COUNTROWS ( _C ) * 0.2, 0 )
RETURN DIVIDE ( SUMX ( TOPN ( _N, _C, [@R], DESC ), [@R] ), SUMX ( _C, [@R] ) )
Customer Churn Risk (No Purchase 90+ Days)	VAR _K = CALCULATE ( MAX ( Fact_Sales[DateKey] ), REMOVEFILTERS () )
VAR _AsOf = DATE ( INT ( _K / 10000 ), INT ( MOD ( _K, 10000 ) / 100 ), MOD ( _K, 100 ) )
RETURN COUNTROWS ( FILTER ( VALUES ( Dim_Customer[CustomerKey] ), Dim_Customer[CustomerKey] <> 0 && VAR _L = CALCULATE ( MAX ( Fact_Sales[DateKey] ), REMOVEFILTERS ( Dim_Date ) ) RETURN NOT ISBLANK ( _L ) && DATEDIFF ( DATE ( INT ( _L / 10000 ), INT ( MOD ( _L, 10000 ) / 100 ), MOD ( _L, 100 ) ), _AsOf, DAY ) > 90 ) )
Average Days to Return	
AVERAGEX(
    Fact_Returns,
    VAR SaleDateKey = Fact_Returns[OriginalSaleDateKey]
    VAR ReturnDateKey = Fact_Returns[ReturnDateKey]
    VAR SaleDate =
        DATE(
            INT(SaleDateKey / 10000),
            INT(MOD(SaleDateKey, 10000) / 100),
            MOD(SaleDateKey, 100)
        )
    VAR ReturnDate =
        DATE(
            INT(ReturnDateKey / 10000),
            INT(MOD(ReturnDateKey, 10000) / 100),
            MOD(ReturnDateKey, 100)
        )
    RETURN
        DATEDIFF(SaleDate, ReturnDate, DAY)
)
Rev/Sqm	
DIVIDE([Total Revenue], SUM(Dim_Store[SizeSqm]))
Doha Revenue	
CALCULATE([Total Revenue], Dim_Store[Municipality] = "Doha")
Al Rayyan Revenue	
CALCULATE([Total Revenue], Dim_Store[Municipality] = "Al Rayyan")
Flagship Store Revenue	
CALCULATE([Total Revenue], Dim_Store[StoreType] = "Flagship Mega Store")
Express Store Revenue	
CALCULATE([Total Revenue], Dim_Store[StoreType] = "Express Store")
Revenue YoY Growth (Value)	
[Total Revenue] - [Revenue PY (Prior Year)]
Revenue MoM Growth %	
DIVIDE([Total Revenue] - [Revenue PM (Prior Month)], [Revenue PM (Prior Month)])
Revenue QoQ Growth %	
DIVIDE([Total Revenue] - [Revenue PQ (Prior Quarter)], [Revenue PQ (Prior Quarter)])
Total Customers PY	
CALCULATE([Total Customers], SAMEPERIODLASTYEAR(Dim_Date[Date]))
Latest Snapshot Key	VAR _End = MAX ( Dim_Date[DateKey] )
RETURN CALCULATE ( MAX ( Fact_Inventory[DateKey] ), REMOVEFILTERS (), Fact_Inventory[DateKey] <= _End )