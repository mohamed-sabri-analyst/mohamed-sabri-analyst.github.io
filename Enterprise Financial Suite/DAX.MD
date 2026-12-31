[Measure]	[Formula]
EBITDA	[Total Revenue] - [Total COGS] - [Total OpEx] + [D&A]
EBITDA Margin %	DIVIDE ( [EBITDA], [Total Revenue] )
Gross Margin %	DIVIDE ( [Gross Profit], [Total Revenue] )
Gross Profit	[Total Revenue] - [Total COGS]

Net Income	[Total Revenue] - [Total COGS] - [Total OpEx] + [Other Income/Expense]
Pre-tax Net Margin	DIVIDE ( [Net Income], [Total Revenue] )
Other Income/Expense	CALCULATE ( SUMX ( VALUES ( Dim_Account[AccountName] ), IF ( Dim_Account[AccountName] = "Interest Expense", -1, 1 ) * CALCULATE ( SUM ( Fact_GL_Actual[Amount] ) ) ), KEEPFILTERS ( Dim_Account[AccountType] = "Other" ) )
Total COGS	CALCULATE ( SUM ( Fact_GL_Actual[Amount] ), KEEPFILTERS ( Dim_Account[AccountType] = "COGS" ) )
Total OpEx	CALCULATE ( SUM ( Fact_GL_Actual[Amount] ), KEEPFILTERS ( Dim_Account[AccountType] = "OpEx" ) )
Total Revenue	CALCULATE ( SUM ( Fact_GL_Actual[Amount] ), KEEPFILTERS ( Dim_Account[AccountType] = "Revenue" ) )
Revenue PY	VAR _Y = MAX ( Dim_Date[Year] )
VAR _Months = CALCULATETABLE ( VALUES ( Dim_Date[MonthStart] ), KEEPFILTERS ( Dim_Date[Year] = _Y ) )
VAR _Prior = SELECTCOLUMNS ( _Months, "M", EDATE ( Dim_Date[MonthStart], -12 ) )
RETURN CALCULATE ( [Total Revenue], ALL ( Dim_Date ), TREATAS ( _Prior, Dim_Date[MonthStart] ) )
Revenue YoY %	VAR _Y = MAX ( Dim_Date[Year] )
VAR _Months = CALCULATETABLE ( VALUES ( Dim_Date[MonthStart] ), KEEPFILTERS ( Dim_Date[Year] = _Y ) )
VAR _Current = CALCULATE ( [Total Revenue], ALL ( Dim_Date ), TREATAS ( _Months, Dim_Date[MonthStart] ) )
VAR _PY = [Revenue PY]
RETURN IF ( NOT ISBLANK ( _PY ), DIVIDE ( _Current - _PY, _PY ) )
Revenue MoM	
CALCULATE ( [Total Revenue], DATEADD ( Dim_Date_Daily[Date], -1, MONTH ) )
Revenue MoM %	DIVIDE ( [Total Revenue] - [Revenue MoM], [Revenue MoM] )
Revenue YTD	TOTALYTD ( [Total Revenue], Dim_Date_Daily[Date] )
EBITDA PY	
CALCULATE ( [EBITDA], SAMEPERIODLASTYEAR ( Dim_Date_Daily[Date] ) )
EBITDA YoY %	DIVIDE ( [EBITDA] - [EBITDA PY], [EBITDA PY] )
Cost & Expense	IF ( HASONEVALUE ( Dim_Account[AccountType] ), SUM ( Fact_Budget[BudgetAmount] ), CALCULATE ( SUM ( Fact_Budget[BudgetAmount] ), KEEPFILTERS ( Dim_Account[AccountType] IN { "COGS", "OpEx" } ) ) )
Budget Variance	VAR _IsIncome = SELECTEDVALUE ( Dim_Account[AccountType] ) = "Revenue" || SELECTEDVALUE ( Dim_Account[AccountName] ) IN { "Interest Income", "FX Gain / (Loss)" }
RETURN IF ( NOT ( ISCROSSFILTERED ( Dim_Region ) || ISCROSSFILTERED ( Dim_Customer ) ), IF ( _IsIncome, [Actual Cost & Expense] - [Cost & Expense], [Cost & Expense] - [Actual Cost & Expense] ) )
Variance  %	IF ( NOT ( ISCROSSFILTERED ( Dim_Region ) || ISCROSSFILTERED ( Dim_Customer ) ), DIVIDE ( [Actual Cost & Expense] - [Cost & Expense], [Cost & Expense] ) )
Net Cash	[Net Cash Flow]
Operating Cash	[Operating Cash Flow]
Investing Cash Flow	
CALCULATE ( SUM ( Fact_CashFlow[Amount] ), Fact_CashFlow[CashFlowCategory] = "Investing Activities" )
Financing Cash Flow	
CALCULATE ( SUM ( Fact_CashFlow[Amount] ), Fact_CashFlow[CashFlowCategory] = "Financing Activities" )
Ending Cash	CALCULATE ( [Net Cash Flow], FILTER ( ALL ( Dim_Date ), Dim_Date[MonthStart] <= MAX ( Dim_Date[MonthStart] ) ) )
Avg Monthly Burn	
VAR MonthsWithOutflow =
    CALCULATE ( DISTINCTCOUNT ( Fact_CashFlow[DateKey] ), Fact_CashFlow[Amount] < 0 )
RETURN
    DIVIDE (
        CALCULATE ( SUM ( Fact_CashFlow[Amount] ), Fact_CashFlow[Amount] < 0 ),
        MonthsWithOutflow
    )
Total AR	
CALCULATE ( SUM ( Fact_AR_Invoices[InvoiceAmount] ), Fact_AR_Invoices[Status] = "Open" )
Total Invoiced	SUM ( Fact_AR_Invoices[InvoiceAmount] )
Invoice Count	COUNTROWS ( Fact_AR_Invoices )
Open Invoices	
CALCULATE ( COUNTROWS ( Fact_AR_Invoices ), Fact_AR_Invoices[Status] = "Open" )
Avg Days to Pay.	
VAR _SelectedCustomers = VALUES ( Dim_Customer[CustomerID] )
VAR _DSOValue = 
    CALCULATE (
        AVERAGEX (
            FILTER ( Fact_AR_Invoices, Fact_AR_Invoices[Status] = "Paid" ),
            DATEDIFF ( Fact_AR_Invoices[InvoiceDate], Fact_AR_Invoices[PaidDate], DAY )
        ),
        TREATAS ( _SelectedCustomers, Fact_AR_Invoices[CustomerID] )
    )
RETURN
    IF ( ISBLANK ( _DSOValue ) || _DSOValue = 0, BLANK (), _DSOValue )

Days Overdue	VAR _AsOf = CALCULATE ( MAX ( Fact_GL_Actual[TransactionDate] ), REMOVEFILTERS () )
RETURN IF ( HASONEVALUE ( Fact_AR_Invoices[InvoiceID] ), DATEDIFF ( SELECTEDVALUE ( Fact_AR_Invoices[DueDate] ), _AsOf, DAY ) )
AR Aging Bucket	
VAR d = [Days Overdue]
RETURN
    SWITCH (
        TRUE (),
        ISBLANK ( d ), "N/A",
        d <= 0, "Current",
        d <= 30, "1-30 Days",
        d <= 60, "31-60 Days",
        d <= 90, "61-90 Days",
        "90+ Days"
    )
Revenue YoY Arrow	IF ( [Revenue YoY %] >= 0, "▲", "▼" )
Revenue KPI Color	
IF ( [Revenue YoY %] >= 0, "#3E8E5A", "#B33951" )
Budget Status Color	SWITCH ( [Budget Variance Status], "Unfavorable", "#B33951", "Favorable", "#3E8E5A", "#D4A62A" )
Total Actual	[Actual Cost & Expense]
Budget Variance Status	VAR _Fav = DIVIDE ( [Budget Variance], [Cost & Expense] )
RETURN IF ( NOT ISBLANK ( _Fav ), SWITCH ( TRUE (), _Fav < -0.05, "Unfavorable", _Fav > 0.05, "Favorable", "On Track" ) )


OpEx excl.D&A	SWITCH ( SELECTEDVALUE ( 'P&L_Structure'[P&L Step] ), "Total Revenue", [Total Revenue], "Total COGS", -[Total COGS], "Gross Profit", 0, "Total OpEx", -( [Total OpEx] - [D&A] ), "EBITDA", 0 )
Actual Cost & Expense	IF ( HASONEVALUE ( Dim_Account[AccountType] ), SUM ( Fact_GL_Actual[Amount] ), CALCULATE ( SUM ( Fact_GL_Actual[Amount] ), KEEPFILTERS ( Dim_Account[AccountType] IN { "COGS", "OpEx" } ) ) )
Over Budget	IF ( NOT ( ISCROSSFILTERED ( Dim_Region ) || ISCROSSFILTERED ( Dim_Customer ) ), COUNTROWS ( FILTER ( CALCULATETABLE ( VALUES ( Dim_Account[AccountID] ), KEEPFILTERS ( Dim_Account[AccountType] IN { "COGS", "OpEx" } ) ), [Actual Cost & Expense] > [Cost & Expense] ) ) )
Budget Variance %	[Variance  %]
Paid Late %	VAR _Customers = VALUES ( Dim_Customer[CustomerID] )
VAR _Paid = CALCULATETABLE ( FILTER ( Fact_AR_Invoices, Fact_AR_Invoices[Status] = "Paid" ), TREATAS ( _Customers, Fact_AR_Invoices[CustomerID] ) )
RETURN DIVIDE ( COUNTROWS ( FILTER ( _Paid, Fact_AR_Invoices[PaidDate] > Fact_AR_Invoices[DueDate] ) ), COUNTROWS ( _Paid ) )
Open AR	
VAR _SelectedCustomers = VALUES ( Dim_Customer[CustomerID] )
RETURN
    CALCULATE (
        SUM ( Fact_AR_Invoices[InvoiceAmount] ),
        Fact_AR_Invoices[Status] = "Open",
        TREATAS ( _SelectedCustomers, Fact_AR_Invoices[CustomerID] )
    )


Open Invoices Count	
VAR _SelectedCustomers = VALUES ( Dim_Customer[CustomerID] )
RETURN
    CALCULATE (
        COUNTROWS ( Fact_AR_Invoices ),
        TREATAS ( _SelectedCustomers, Fact_AR_Invoices[CustomerID] )
    )

D&A	CALCULATE ( SUM ( Fact_GL_Actual[Amount] ), KEEPFILTERS ( Dim_Account[AccountName] = "Depreciation & Amortization" ) )
Net Cash Flow	SUM ( Fact_CashFlow[Amount] )
Operating Cash Flow	CALCULATE ( [Net Cash Flow], KEEPFILTERS ( Fact_CashFlow[CashFlowCategory] = "Operating Activities" ) )
Revenue Budget	CALCULATE ( SUM ( Fact_Budget[BudgetAmount] ), KEEPFILTERS ( Dim_Account[AccountType] = "Revenue" ) )
COGS Budget	CALCULATE ( SUM ( Fact_Budget[BudgetAmount] ), KEEPFILTERS ( Dim_Account[AccountType] = "COGS" ) )
OpEx Budget	CALCULATE ( SUM ( Fact_Budget[BudgetAmount] ), KEEPFILTERS ( Dim_Account[AccountType] = "OpEx" ) )
Revenue Variance %	DIVIDE ( [Total Revenue] - [Revenue Budget], [Revenue Budget] )
COGS Variance %	DIVIDE ( [Total COGS] - [COGS Budget], [COGS Budget] )
OpEx Variance %	DIVIDE ( [Total OpEx] - [OpEx Budget], [OpEx Budget] )