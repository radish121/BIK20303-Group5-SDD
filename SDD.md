# Software Design Document (SDD)
## Mirzas Enterprise Sales Management System

**Course:** BIK20303 | **Group:** 5

**Team Members:**
- Maisarah Binti Hamrizal (CI250127)
- Siti Nur Syuhaida Binti Farizad (CI250054)
- Ainaa Nabila Binti Mohamed Sham (CI250081)
- Tasnim Mohamed Ibrahim Hassan (AI250030)

---

## 1. Introduction

### 1.1 Project Description
The Mirzas Enterprise Sales Management System is designed for a grocery store to make daily sales activities easier and more organized.

### 1.2 Scope
The system allows staff to log in, enter product codes and quantities, calculate purchase totals, and process customer payments using cash or QR payment. It calculates change for cash payments and saves completed transactions in the database. The owner can access the dashboard to view daily sales, check previous transactions, and filter sales records by date. The system also provides product and inventory management to help the owner manage product information and stock quantities.

### 1.3 Objectives
- To make the sales process faster and easier
- To reduce manual calculation mistakes
- To store sales transactions in an organized database
- To allow the owner to monitor daily sales
- To provide an easy way to search previous sales records
- To help the owner manage products and inventory
- To control system access based on user roles

---

## 2. System Overview

## 3. System Architecture

## 4. Module Design (PDL)
### 4.1 Admin Login
BEGIN
INPUT username, password
SEARCH user account using username
IF user account exists AND password is valid THEN
CHECK user role
IF user role = "Staff" THEN
DISPLAY Sales Screen
ELSE IF user role = "Owner" THEN
DISPLAY Owner Dashboard
END IF
ELSE
DISPLAY "Invalid username or password"
END IF
END
### 4.2 Dashboard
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
### 4.3 Product Management
BEGIN

    DISPLAY Product Management Page
    DISPLAY Product List

    WHILE Admin is logged in

        IF Admin selects "Search Product" THEN
            INPUT searchKeyword
            SEARCH product by name or product code
            DISPLAY matching products
        END IF

        IF Admin selects "Add Product" THEN
            DISPLAY Add Product Form

            INPUT productName
            INPUT productCode
            INPUT productCategory
            INPUT unitPrice
            INPUT stockQuantity

            IF all fields are valid THEN
                SAVE new product
                DISPLAY updated Product List
            ELSE
                DISPLAY error message
            END IF
        END IF

        IF Admin selects "Edit Product" THEN
            SELECT product
            DISPLAY existing product details

            INPUT updated product details

            IF details are valid THEN
                UPDATE product information
                DISPLAY updated Product List
            ELSE
                DISPLAY error message
            END IF
        END IF

        IF Admin selects "Delete Product" THEN
            SELECT product
            DISPLAY deletion confirmation

            IF Admin confirms deletion THEN
                DELETE selected product
                DISPLAY updated Product List
            ELSE
                CANCEL deletion
            END IF
        END IF

    END WHILE

END
### 4.4 Inventory Management
PROCEDURE AdjustStock(productCode, adjustmentType, quantity)
    INPUT: productCode (String), adjustmentType (String), quantity (Integer)
    OUTPUT: updatedProduct OR ErrorMessage
    IF productCode IS EMPTY OR adjustmentType IS EMPTY OR quantity IS EMPTY THEN
        RETURN "Error: All fields are required"
    END IF
    IF quantity <= 0 THEN
        RETURN "Error: Quantity must be greater than 0"
    END IF
    productRecord <- QueryDatabase(productCode)
    IF productRecord EXISTS THEN
        IF adjustmentType = "Add Stock" THEN
            newStock <- productRecord.currentStock + quantity
        END IF
        UpdateDatabase(productCode, newStock)
        status <- GetStockStatus(newStock, productRecord.minimumStock)
        RETURN updatedProduct(productCode, newStock, status)
    ELSE
        RETURN "Error: Product not found"
    END IF
END PROCEDURE

PROCEDURE GetStockStatus(currentStock, minimumStock)
    INPUT: currentStock (Integer), minimumStock (Integer)
    OUTPUT: status (String)
    IF currentStock = 0 THEN
        RETURN "Out of Stock"
    ELSE IF currentStock <= minimumStock THEN
        RETURN "Low Stock"
    ELSE
        RETURN "In Stock"
    END IF
END PROCEDURE

## 5. Database Design

## 6. User Interface Design
