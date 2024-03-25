# The SQL UNION Operator

The UNION operator is used to combine the result-set of two or more SELECT statements.

- Every SELECT statement within UNION must have the same number of columns
- The columns must also have similar data types
- The columns in every SELECT statement must also be in the same order


UNION Syntax

    SELECT column_name(s) FROM table1
    UNION
    SELECT column_name(s) FROM table2;

UNION ALL Syntax

The UNION operator selects only distinct values by default. To allow duplicate values, use UNION ALL:

    SELECT column_name(s) FROM table1
    UNION ALL
    SELECT column_name(s) FROM table2;

Note: The column names in the result-set are usually equal to the column names in the first SELECT statement.

Database Example: Customers Table & Suppliers Table

Customers Table:

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/eaa82534-9f1e-49a6-af3a-61e78948dfa6)

Supplies Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/75a0ce36-7446-498c-9381-115f75afc2e3)

Example: 

The following SQL statement returns the cities (only distinct values) from both the "Customers" and the "Suppliers" table:

    SELECT City FROM Customers
    UNION
    SELECT City FROM Suppliers
    ORDER BY City;

Note: If some customers or suppliers have the same city, each city will only be listed once, because UNION selects only distinct values. Use UNION ALL to also select duplicate values!

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/3909ce5a-f7c9-44e7-9d6d-16d88020ac44)


### UNION ALL Example: 

The following SQL statement returns the cities (duplicate values also) from both the "Customers" and the "Suppliers" table:

    SELECT City FROM Customers
    UNION ALL
    SELECT City FROM Suppliers
    ORDER BY City;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/b8d0eb07-5d29-44dc-a65d-05c3ff7c565f)


### SQL UNION with WHERE

The following SQL statement returns the German cities (only distinct values) from both the "Customers" and the "Suppliers" table:

Example
 
    SELECT City, Country FROM Customers
    WHERE Country='Germany'
    UNION
    SELECT City, Country FROM Suppliers
    WHERE Country='Germany'
    ORDER BY City;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/a866f5c7-bcb1-4a0c-8935-1a697137805f)


### SQL UNION ALL With WHERE

The following SQL statement returns the German cities (duplicate values also) from both the "Customers" and the "Suppliers" table:

Example

    SELECT City, Country FROM Customers
    WHERE Country='Germany'
    UNION ALL
    SELECT City, Country FROM Suppliers
    WHERE Country='Germany'
    ORDER BY City;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/cdfb810a-77a5-4a23-999b-244b4183bf91)


Another UNION Example: 

The following SQL Statement lists all customers and suppliers: 

    SELECT 'Customer' AS Type, ContactName, City, Country
    FROM Customers
    UNION
    SELECT 'Supplier', ContactName, City, Country
    FROM Suppliers;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/abc09653-ea50-4e7d-98ed-790ebec3feb6)


Notice the "AS Type" above - it is an alias. [SQL Aliases](https://www.w3schools.com/sql/sql_alias.asp) are used to give a table or a column a temporary name. An alias only exists for the duration of the query. So, here we have created a temporary column named "Type", that list whether the contact person is a "Customer" or a "Supplier".

# SQL GROUP BY Statement

The GROUP BY statement groups rows that have the same values into summary rows, like "find the number of customers in each country".

The GROUP BY statement is often used with aggregate functions (COUNT(), MAX(), MIN(), SUM(), AVG()) to group the result-set by one or more columns.

GROUP BY Syntax

    SELECT column_name(s)
    FROM table_name
    WHERE condition
    GROUP BY column_name(s)
    ORDER BY column_name(s);

Database Example: Customers

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/f4fe0331-8b4a-4cb4-aae5-de2ec18af842)

Examples: 

The following SQL statement lists the number of customers in each country: 

    SELECT COUNT(CustomerID), Country
    FROM Customers
    GROUP BY Country;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/82df6be7-ed45-43d2-95d4-b696ac70d461)


The following SQL statement lists the number of customers in each country, sorted high to low: 

    SELECT COUNT(CustomerID), Country
    FROM Customers
    GROUP BY Country
    ORDER BY COUNT(CustomerID) DESC;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/6b5331ce-79b1-45e0-9aad-f290380d0991)


Another Database Example: Orders Table and Shippers Table

Orders Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/689c8b25-e03a-4494-893d-6b6501ed7c79)

Shippers Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/0567bd9e-9ade-455d-b11d-3c8aacadfa77)

GROUP BY with JOIN Example

The following SQL statement lists the number of orders sent by each shipper:

    SELECT Shippers.ShipperName, COUNT(Orders.OrderID) AS NumberOfOrders FROM Orders
    LEFT JOIN Shippers 
    ON Orders.ShipperID = Shippers.ShipperID
    GROUP BY ShipperName;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/a1c01e25-cbf0-4272-aeb5-9e8044d497e7)


SQL HAVING Clause

The HAVING clause was added to SQL because the WHERE keyword cannot be used with aggregate functions.

HAVING Syntax

    SELECT column_name(s)
    FROM table_name
    WHERE condition
    GROUP BY column_name(s)
    HAVING condition
    ORDER BY column_name(s);

Database Example: Customers Table

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/38d6e7b6-59c9-44c5-80cb-cbc7d7af799a)

HAVING Examples:

The following SQL statement lists the number of customers in each country. Only include countries with more than 5 customers:

    SELECT COUNT(CustomerID), Country
    FROM Customers
    GROUP BY Country
    HAVING COUNT(CustomerID) > 5;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/e90887ee-f43a-4df3-b255-d852638d5145)

The following SQL statement lists the number of customers in each country, sorted high to low (Only include countries with more than 5 customers):

    SELECT COUNT(CustomerID), Country
    FROM Customers
    GROUP BY Country
    HAVING COUNT(CustomerID) > 5
    ORDER BY COUNT(CustomerID) DESC;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/872f9719-e1c4-4a7a-b5f8-87c57b868050)

Another Database Example: Orders Table and Employees Table

Orders Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/6b186e15-d532-4155-a4a0-b626b1b6a2be)

Employees Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/a69f5349-c5f8-46a1-9e7a-127c51260009)

More HAVING Examples: 

The following SQL statement lists the employees that have registered more than 10 orders: 

    SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
    FROM (Orders
    INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID)
    GROUP BY LastName
    HAVING COUNT(Orders.OrderID) > 10;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/8586e3f6-3974-488f-8bf1-702f42d4cc55)

The following SQL statement lists if the employees "Davolio" or Fuller" have registered more than 25 orders: 

Example: 

    SELECT Employees.LastName, COUNT(Orders.OrderID) AS NumberOfOrders
    FROM Orders
    INNER JOIN Employees ON Orders.EmployeeID = Employees.EmployeeID
    WHERE LastName = 'Davolio' OR LastName = 'Fuller'
    GROUP BY LastName
    HAVING COUNT(Orders.OrderID) > 25;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/38460d5b-9cd3-491a-9a50-0fbf4e71e16f)
