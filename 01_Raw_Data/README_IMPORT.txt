RetailNova India Pvt Ltd — Synthetic Power BI dataset
All records are fictional, reproducible using seed 20261117. INR amounts.
Import all CSVs with Power BI > Get Data > Text/CSV.
IMPORTANT: Sales.GrossSalesINR is BEFORE returns (but AFTER discounts). SalesReturns.ReturnAmountINR is a separate amount; subtract approved/refunded returns in net sales measures as appropriate.
Sales.OrderLineID is unique. Returns.OrderLineID references Sales.OrderLineID. Products.SupplierID references Suppliers.SupplierID. Purchases.SupplierID equals the supplier of the purchased product.
InventorySnapshots is a monthly operational stock observation, NOT a ledger reconciled to purchases and sales. Use latest snapshot for current stock; do not SUM stock across dates.
SalesTargets.MonthStart is first day of month. Date.Date is unique. Targets represent simulated plans.
Dates are ISO yyyy-mm-dd; set Date type in Power Query. Monetary columns are Decimal Number; quantity columns Whole Number.
Note: Purchases can have delivery after planned date, and some orders are in transit.
Suggested relationships: Stores 1:* Sales/Purchases/InventorySnapshots/SalesTargets; Products 1:* Sales/Purchases/InventorySnapshots; Customers 1:* Sales; Suppliers 1:* Products and Purchases (be careful: multiple paths; keep Purchases.SupplierID relationship inactive or omit it); Sales 1:* SalesReturns on OrderLineID; Date 1:* Sales on OrderDate (other date roles via inactive relationships or separate date tables).
