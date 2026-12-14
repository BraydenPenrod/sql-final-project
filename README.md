# sql-final-project
--The goal for this project was to analyze the data of Northwind, a store that sells consumable products.
SELECT *
FROM "Orders Qry" oq  ;

SELECT COUNT(DISTINCT et.TerritoryID) AS Unique_Territories
FROM EmployeeTerritories et;

SELECT
    CustomerID,
    COUNT(OrderID) AS Total_Orders
FROM "Orders Qry" oq 
LEFT JOIN Orders
    ON Orders.CustomerID = Orders.CustomerID
GROUP BY
    CustomerID
ORDER BY Total_Orders DESC;

SELECT
    Categories.CategoryName,
    COUNT(Products.ProductID) AS Total_Products
FROM Categories
INNER JOIN Products
    ON Categories.CategoryID = Products.CategoryID
GROUP BY Categories.CategoryName
ORDER BY Total_Products DESC;

SELECT
    ProductName,
    UnitPrice
FROM Products
WHERE UnitPrice > (
    SELECT AVG(UnitPrice)
    FROM Products
)
ORDER BY UnitPrice DESC;

SELECT FirstName, LastName, ReportsTo
FROM Employees
WHERE ReportsTo = 2;


-- This is a large, diverse company, serving 49 unique territories.
-- It was surprising to see that Confections had the most diverse selection.
