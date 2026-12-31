[Measure]	[Formula]
Actual Amount QAR	CALCULATE ( SUM ( FactFinancials[AmountQAR] ), DimScenario[Scenario] = "Actual", KEEPFILTERS ( DimAccount[AccountGroup] <> "Financing" ) ) + CALCULATE ( SUM ( FactFinancials[SignedAmountQAR] ), DimScenario[Scenario] = "Actual", KEEPFILTERS ( DimAccount[AccountGroup] = "Financing" ) )
Budget Amount QAR	CALCULATE ( SUM ( FactFinancials[AmountQAR] ), DimScenario[Scenario] = "Budget", KEEPFILTERS ( DimAccount[AccountGroup] <> "Financing" ) ) + CALCULATE ( SUM ( FactFinancials[SignedAmountQAR] ), DimScenario[Scenario] = "Budget", KEEPFILTERS ( DimAccount[AccountGroup] = "Financing" ) )
Forecast Amount QAR	CALCULATE ( SUM ( FactFinancials[AmountQAR] ), DimScenario[Scenario] = "Forecast", KEEPFILTERS ( DimAccount[AccountGroup] <> "Financing" ) ) + CALCULATE ( SUM ( FactFinancials[SignedAmountQAR] ), DimScenario[Scenario] = "Forecast", KEEPFILTERS ( DimAccount[AccountGroup] = "Financing" ) )
Actual P&L QAR	CALCULATE ( SUM ( FactFinancials[SignedAmountQAR] ), DimScenario[Scenario] = "Actual" )
Budget P&L QAR	CALCULATE ( SUM ( FactFinancials[SignedAmountQAR] ), DimScenario[Scenario] = "Budget" )
Forecast P&L QAR	CALCULATE ( SUM ( FactFinancials[SignedAmountQAR] ), DimScenario[Scenario] = "Forecast" )
Revenue	CALCULATE ( [Actual Amount QAR], DimAccount[AccountGroup] = "Revenue" )
Cost of Services	CALCULATE ( [Actual Amount QAR], DimAccount[AccountGroup] = "Cost of Services" )
Operating Expenses	CALCULATE ( [Actual Amount QAR], DimAccount[AccountGroup] = "Operating Expenses" )
Gross Profit	[Revenue] - [Cost of Services]
EBITDA	[Gross Profit] - [Operating Expenses]
D&A	CALCULATE ( [Actual Amount QAR], DimAccount[AccountGroup] = "Depreciation & Amortization" )
EBIT	[EBITDA] - [D&A]
Financing Net P&L	CALCULATE ( [Actual P&L QAR], DimAccount[AccountGroup] = "Financing" )
Net Profit	[EBIT] + [Financing Net P&L]
Revenue Budget	CALCULATE ( [Budget Amount QAR], DimAccount[AccountGroup] = "Revenue" )
Cost of Services Budget	CALCULATE ( [Budget Amount QAR], DimAccount[AccountGroup] = "Cost of Services" )
Operating Expenses Budget	CALCULATE ( [Budget Amount QAR], DimAccount[AccountGroup] = "Operating Expenses" )
EBITDA Budget	[Revenue Budget] - [Cost of Services Budget] - [Operating Expenses Budget]
Revenue Forecast	CALCULATE ( [Forecast Amount QAR], DimAccount[AccountGroup] = "Revenue" )
Cost of Services Forecast	CALCULATE ( [Forecast Amount QAR], DimAccount[AccountGroup] = "Cost of Services" )
Operating Expenses Forecast	CALCULATE ( [Forecast Amount QAR], DimAccount[AccountGroup] = "Operating Expenses" )
EBITDA Forecast	[Revenue Forecast] - [Cost of Services Forecast] - [Operating Expenses Forecast]
Gross Margin %	DIVIDE ( [Gross Profit], [Revenue] )
EBITDA Margin %	DIVIDE ( [EBITDA], [Revenue] )
Net Margin %	DIVIDE ( [Net Profit], [Revenue] )
Opex % Revenue	DIVIDE ( [Operating Expenses], [Revenue] )
Variance Fav/(Unfav) QAR	[Actual P&L QAR] - [Budget P&L QAR]
Variance %	DIVIDE ( [Variance Fav/(Unfav) QAR], ABS ( [Budget P&L QAR] ) )
Revenue Var QAR	[Revenue] - [Revenue Budget]
Revenue Var %	DIVIDE ( [Revenue Var QAR], [Revenue Budget] )
EBITDA Var QAR	[EBITDA] - [EBITDA Budget]
EBITDA Var %	DIVIDE ( [EBITDA Var QAR], [EBITDA Budget] )
Forecast Accuracy %	1 - DIVIDE ( SUMX ( VALUES ( DimDate[YearMonth] ), ABS ( [EBITDA] - [EBITDA Forecast] ) ), SUMX ( VALUES ( DimDate[YearMonth] ), ABS ( [EBITDA] ) ) )
Forecast Bias %	DIVIDE ( [EBITDA Forecast] - [EBITDA], [EBITDA] )
Revenue PY	CALCULATE ( [Revenue], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
Revenue YoY %	IF ( HASONEVALUE ( DimDate[Year] ), DIVIDE ( [Revenue] - [Revenue PY], [Revenue PY] ) )
EBITDA PY	CALCULATE ( [EBITDA], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
EBITDA YoY %	IF ( HASONEVALUE ( DimDate[Year] ), DIVIDE ( [EBITDA] - [EBITDA PY], [EBITDA PY] ) )
Net Profit PY	CALCULATE ( [Net Profit], SAMEPERIODLASTYEAR ( DimDate[Date] ) )
Net Profit YoY %	IF ( HASONEVALUE ( DimDate[Year] ), DIVIDE ( [Net Profit] - [Net Profit PY], [Net Profit PY] ) )
Revenue YTD	TOTALYTD ( [Revenue], DimDate[Date] )
EBITDA YTD	TOTALYTD ( [EBITDA], DimDate[Date] )
Total Cost Actual	[Cost of Services] + [Operating Expenses]
Total Cost Budget	[Cost of Services Budget] + [Operating Expenses Budget]
Cost Variance Fav/(Unfav) QAR	[Total Cost Budget] - [Total Cost Actual]
Budget Utilization %	DIVIDE ( [Total Cost Actual], [Total Cost Budget] )
Overspent Cost Centers	COUNTROWS ( FILTER ( VALUES ( DimCostCenter[CostCenter] ), [Cost Variance Fav/(Unfav) QAR] < 0 ) )
Staff Costs	CALCULATE ( [Actual Amount QAR], DimAccount[AccountName] = "Staff Costs" )
IT Spend	CALCULATE ( [Actual Amount QAR], DimAccount[AccountName] = "IT & Software" )
Capex Actual	CALCULATE ( SUM ( FactCapex[AmountQAR] ), DimScenario[Scenario] = "Actual" )
Capex Budget	CALCULATE ( SUM ( FactCapex[AmountQAR] ), DimScenario[Scenario] = "Budget" )
Capex Spent To Date	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( [Capex Actual], REMOVEFILTERS ( DimDate ), DimDate[Date] <= AsOf )
Capex Budget To Date	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( [Capex Budget], REMOVEFILTERS ( DimDate ), DimDate[Date] <= AsOf )
Approved Capex Budget	SUM ( DimProject[ApprovedBudgetQAR] )
Capex % of Approved	DIVIDE ( [Capex Spent To Date], [Approved Capex Budget] )
Capex Overrun %	DIVIDE ( [Capex Spent To Date] - [Capex Budget To Date], [Capex Budget To Date] )
Delayed Projects	CALCULATE ( COUNTROWS ( DimProject ), DimProject[Status] = "Delayed" )
Completed Projects	CALCULATE ( COUNTROWS ( DimProject ), DimProject[Status] = "Completed" )
AR Balance QAR	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactARInvoices, FactARInvoices[InvoiceDate] <= AsOf && ( ISBLANK ( FactARInvoices[PaidDate] ) || FactARInvoices[PaidDate] > AsOf ) ), FactARInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
Overdue AR QAR	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactARInvoices, FactARInvoices[InvoiceDate] <= AsOf && FactARInvoices[DueDate] < AsOf && ( ISBLANK ( FactARInvoices[PaidDate] ) || FactARInvoices[PaidDate] > AsOf ) ), FactARInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
AR Overdue %	DIVIDE ( [Overdue AR QAR], [AR Balance QAR] )
Revenue Last 3M	CALCULATE ( [Revenue], DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH ) )
DSO (days)	DIVIDE ( [AR Balance QAR], [Revenue Last 3M] ) * 90
AP Balance QAR	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactAPInvoices, FactAPInvoices[InvoiceDate] <= AsOf && ( ISBLANK ( FactAPInvoices[PaidDate] ) || FactAPInvoices[PaidDate] > AsOf ) ), FactAPInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
Cost Last 3M	CALCULATE ( [Total Cost Actual], DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH ) )
DPO (days)	DIVIDE ( [AP Balance QAR], [Cost Last 3M] ) * 90
Net Working Capital QAR	[AR Balance QAR] - [AP Balance QAR]
AR 1-30 Days Overdue	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactARInvoices, FactARInvoices[InvoiceDate] <= AsOf && ( ISBLANK ( FactARInvoices[PaidDate] ) || FactARInvoices[PaidDate] > AsOf ) && AsOf - FactARInvoices[DueDate] >= 1 && AsOf - FactARInvoices[DueDate] <= 30 ), FactARInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
AR 31-60 Days Overdue	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactARInvoices, FactARInvoices[InvoiceDate] <= AsOf && ( ISBLANK ( FactARInvoices[PaidDate] ) || FactARInvoices[PaidDate] > AsOf ) && AsOf - FactARInvoices[DueDate] >= 31 && AsOf - FactARInvoices[DueDate] <= 60 ), FactARInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
AR 61-90 Days Overdue	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactARInvoices, FactARInvoices[InvoiceDate] <= AsOf && ( ISBLANK ( FactARInvoices[PaidDate] ) || FactARInvoices[PaidDate] > AsOf ) && AsOf - FactARInvoices[DueDate] >= 61 && AsOf - FactARInvoices[DueDate] <= 90 ), FactARInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
AR 90+ Days Overdue	VAR AsOf = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUMX ( FILTER ( FactARInvoices, FactARInvoices[InvoiceDate] <= AsOf && ( ISBLANK ( FactARInvoices[PaidDate] ) || FactARInvoices[PaidDate] > AsOf ) && AsOf - FactARInvoices[DueDate] >= 91 ), FactARInvoices[AmountQAR] ), REMOVEFILTERS ( DimDate ) )
Closing Cash QAR	VAR d = MAX ( DimDate[Date] ) RETURN CALCULATE ( SUM ( FactCashFlow[ClosingCashQAR] ), FactCashFlow[MonthEndDate] = d )
Operating Cash Flow	SUM ( FactCashFlow[OperatingCashFlowQAR] )
Investing Cash Flow	SUM ( FactCashFlow[InvestingCashFlowQAR] )
Financing Cash Flow	SUM ( FactCashFlow[FinancingCashFlowQAR] )
Net Cash Flow	[Operating Cash Flow] + [Investing Cash Flow] + [Financing Cash Flow]
Free Cash Flow	[Operating Cash Flow] + [Investing Cash Flow]
Variance Color	VAR v = [Variance Fav/(Unfav) QAR] RETURN SWITCH ( TRUE (), ISBLANK ( v ), "#4A5568", v > 0, "#2E8B57", v < 0, "#C0392B", "#4A5568" )
Revenue YoY Color	VAR d = [Revenue YoY %] RETURN SWITCH ( TRUE (), ISBLANK ( d ), "#4A5568", d > 0, "#2E8B57", d < 0, "#C0392B", "#4A5568" )
EBITDA Var Color	VAR d = [EBITDA Var %] RETURN SWITCH ( TRUE (), ISBLANK ( d ), "#4A5568", d >= 0, "#2E8B57", d >= -0.03, "#C9A227", "#C0392B" )
Budget Utilization Color	VAR u = [Budget Utilization %] RETURN SWITCH ( TRUE (), ISBLANK ( u ), "#4A5568", u <= 1, "#2E8B57", u <= 1.03, "#C9A227", "#C0392B" )
DSO Color	VAR d = [DSO (days)] RETURN SWITCH ( TRUE (), ISBLANK ( d ), "#4A5568", d <= 60, "#2E8B57", d <= 75, "#C9A227", "#C0392B" )
As Of Text	"As of " & FORMAT ( CALCULATE ( MAX ( DimDate[Date] ), ALLSELECTED ( DimDate ) ), "dd mmm yyyy" ) & "  ·  QAR  ·  Simulated data"
Sub vs Budget	
"vs budget " & FORMAT ( [EBITDA Budget] / 1000000, "#,0.0" ) & "M"
Sub Revenue	VAR v = [Revenue YoY %] RETURN IF ( ISBLANK ( v ), "n/a", IF ( v > 0, "▲ ", IF ( v < 0, "▼ ", "● " ) ) & FORMAT ( ABS ( v ), "0.0%" ) )
Sub EBITDA	VAR v = [EBITDA YoY %] RETURN IF ( ISBLANK ( v ), "n/a", IF ( v > 0, "▲ ", IF ( v < 0, "▼ ", "● " ) ) & FORMAT ( ABS ( v ), "0.0%" ) )
Sub Net Profit	VAR v = [Net Profit YoY %] RETURN IF ( ISBLANK ( v ), "n/a", IF ( v > 0, "▲ ", IF ( v < 0, "▼ ", "● " ) ) & FORMAT ( ABS ( v ), "0.0%" ) )
Sub EBITDA Var	VAR v = [EBITDA Var QAR] RETURN IF ( ISBLANK ( v ), "n/a", IF ( v > 0, "▲ ", IF ( v < 0, "▼ ", "● " ) ) & FORMAT ( ABS ( v ) / 1000000, "#,0.0" ) & "M" )
Sub Forecast Accuracy	"EBITDA, monthly"
Sub Cash	"as of " & FORMAT ( MAX ( DimDate[Date] ), "dd mmm yyyy" )
EBITDA YoY Color	VAR d = [EBITDA YoY %] RETURN SWITCH ( TRUE (), ISBLANK ( d ), "#4A5568", d > 0, "#2E8B57", d < 0, "#C0392B", "#4A5568" )
Net Profit YoY Color	VAR d = [Net Profit YoY %] RETURN SWITCH ( TRUE (), ISBLANK ( d ), "#4A5568", d > 0, "#2E8B57", d < 0, "#C0392B", "#4A5568" )
Sub EBITDA Var Label	"vs budget " & FORMAT ( [EBITDA Budget] / 1000000, "#,0.0" ) & "M"
Capex Overrun Color	VAR o = [Capex Overrun %] RETURN SWITCH ( TRUE (), ISBLANK ( o ), "#4A5568", o <= 0, "#2E8B57", o <= 0.03, "#C9A227", "#C0392B" )