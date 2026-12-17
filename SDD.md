## Component 5.6: Interactive Dashboard and Analytics (PDL)

PROCEDURE LoadOwnerDashboard(selectedDate)
  IF selectedDate IS EMPTY THEN
    SET selectedDate = TodayDate()
  END IF

  transactionRecords <- RetrieveTransactions(selectedDate)

  IF transactionRecords IS EMPTY THEN
    DISPLAY "No sales data available for the selected date"
    SET totalSales = 0
    SET totalTransactions = 0
    SET cashSales = 0
    SET qrSales = 0
  ELSE
    SET totalSales = 0
    SET cashSales = 0
    SET qrSales = 0
    SET totalTransactions = COUNT(transactionRecords)

    FOR EACH record IN transactionRecords DO
      totalSales <- totalSales + record.totalAmount
      IF record.paymentType = "Cash" THEN
        cashSales <- cashSales + record.totalAmount
      ELSE IF record.paymentType = "QR" THEN
        qrSales <- qrSales + record.totalAmount
      END IF
    END FOR
  END IF

  UPDATE LiveCounters(totalSales, totalTransactions, cashSales, qrSales)
  GENERATE SalesTrendBarChart(last7DaysRecords)
  GENERATE PaymentBreakdownPieChart(cashSales, qrSales)
  DISPLAY RecentTransactionsList(transactionRecords)

  RETURN "Dashboard loaded successfully"
END PROCEDURE
