# SQL JOIN

A JOIN clause is used to combine rows from two or more tables, based on a related column between them. 

Example of Tables: 

**Orders Table**

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/71e00cc6-6f75-431d-882e-778bca9d84ac)


**Then look at a select from the "Customers" table:** 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/4d4d95ec-56eb-4bb6-9e20-5b5e08f83608)


Notice that the "CustomerID" column in the "Orders" table refers to the "CustomerID" in the "Customers" table. The relationship between the two tables above is the "CustomerID" column.

Then, we can create the following SQL statement (that contains an INNER JOIN), that selects records that have matching values in both tables:


    SELECT Orders.OrderID, Customers.CustomerName, Orders.OrderDate
    FROM Orders
    INNER JOIN Customers ON Orders.CustomerID=Customers.CustomerID;

OUTPUT

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/bdbed6f6-276d-48df-bb05-aef3eb123e4b)


### Different Types of SQL JOINs

Here are the different types of the JOINs in SQL: 

- (INNER) JOIN: Returns records that have matching values in both tables
- LEFT (OUTER) JOIN: Returns all records from the left table, and the matched records from the right table
- RIGHT (OUTER) JOIN: Returns all records from the right table, and the matched records from the left table
- FULL (OUTER) JOIN: Returns all records when there is a match in either left or right table

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/91b576f8-4ece-4bc2-a7ae-f19f9c6bb698)


# SQL INNER JOIN: 

The INNER JOIN keyword selects records that have matching values in both tables.

Let's look at a selection of the [Products](https://www.w3schools.com/sql/trysql.asp?filename=trysql_products) table:

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/48049b06-4044-4284-a62e-38156b72f4f3)


And a selection of the [Categories](https://www.w3schools.com/sql/trysql.asp?filename=trysql_categories) table:

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/c2177ae9-a402-45c2-bfc2-bff319dd2e82)


We will join the Products table with the Categories table, by using the CategoryID field from both tables:


**EXAMPLE:**

    SELECT ProductID, ProductName, CategoryName 
    FROM Products
    INNER JOIN Categories ON Products.CategoryID = Categories.CategoryID;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/5266c81c-88c4-4d38-9fb3-c82854464816)

Note: The INNER JOIN keyword returns only rows with a match in both tables. Which means that if you have a product with no CategoryID, or with a CategoryID that is not present in the Categories table, that record would not be returned in the result.

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/da5c71ed-b856-4fbf-a07d-c257ea0372e7)


Syntax: 

    SELECT column_name(s)
    FROM table1
    INNER JOIN table2
    ON table1.column_name = table2.column_name;


Naming the Columns:

It is a good practice to include the table name when specifying columns in the SQL statement.

Example

Specify the table names:

    SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
    FROM Products
    INNER JOIN Categories 
    ON Products.CategoryID = Categories.CategoryID;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/3cb16c76-7355-4a07-b019-81db488b140a)


The example above works without specifying table names, because none of the specified column names are present in both tables. If you try to include CategoryID in the SELECT statement, you will get an error if you do not specify the table name (because CategoryID is present in both tables).


### JOIN or INNER JOIN

JOIN and INNER JOIN will return the same result.

INNER is the default join type for JOIN, so when you write JOIN the parser actually writes INNER JOIN.

Example

JOIN is the same as INNER JOIN:

    SELECT Products.ProductID, Products.ProductName, Categories.CategoryName
    FROM Products
    JOIN Categories ON Products.CategoryID = Categories.CategoryID;


### JOIN Three Tables

The following SQL statement selects all orders with customer and shipper information:

Example

    SELECT Orders.OrderID, Customers.CustomerName, Shippers.ShipperName
    FROM ((Orders
    INNER JOIN Customers ON Orders.CustomerID = Customers.CustomerID)
    INNER JOIN Shippers ON Orders.ShipperID = Shippers.ShipperID);

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/add0a75c-1e14-4275-b5a9-ff717b40f97c)

# LEFT JOIN Keyword

The LEFT JOIN keyword returns all records from the left table (table1), and the matching records from the right table (table2). The result is 0 records from the right side, if there is no match.

LEFT JOIN Syntax

    SELECT column_name(s)
    FROM table1
    LEFT JOIN table2
    ON table1.column_name = table2.column_name;

Note: In some databases LEFT JOIN is called LEFT OUTER JOIN.

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/c5b3255e-a23d-4002-b49f-64179ca1f2b6)

Database Example: Customers Table & Orders Table

Customers Table:

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/d37b56b4-d5d0-458e-b5a9-12c79efec9b5)


Orders Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/f3d78bd4-f3b7-4fe9-b306-c612cf371889)


Example: 

The following SQL statement will select all customers, and any orders they might have:

    SELECT Customers.CustomerName, Orders.OrderID
    FROM Customers
    LEFT JOIN Orders 
    ON Customers.CustomerID = Orders.CustomerID
    ORDER BY Customers.CustomerName;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/3377724a-0d4a-4f51-89e1-884a75496908)


Note: The LEFT JOIN keyword returns all records from the left table (Customers), even if there are no matches in the right table (Orders).


# RIGHT JOIN Keyword:

The RIGHT JOIN keyword returns all records from the right table (table2), and the matching records from the left table (table1). The result is 0 records from the left side, if there is no match.

RIGHT JOIN Syntax

    SELECT column_name(s)
    FROM table1
    RIGHT JOIN table2
    ON table1.column_name = table2.column_name;

Note: In some databases RIGHT JOIN is called RIGHT OUTER JOIN.

Database Example: Orders Table and Employees Table

Orders Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/20770767-433c-46bc-bb4f-cc4bc8065e41)

Employees Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/8a416776-2c3b-48f6-b5a9-0c734ba4a4df)

Example: 

The following SQL Statement will return all employees, and any orders they might have placed: 

    SELECT Orders.OrderID, Employees.LastName, Employees.FirstName
    FROM Orders
    RIGHT JOIN Employees 
    ON Orders.EmployeeID = Employees.EmployeeID
    ORDER BY Orders.OrderID;

Note: The RIGHT JOIN keyword returns all records from the right table (Employees), even if there are no matches in the left table (Orders).

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/3095675c-3520-4a35-a7a4-2056fbac22a2)

# FULL OUTER JOIN Keyword

The FULL OUTER JOIN keyword returns all records when there is a match in left (table1) or right (table2) table records.

Tip: FULL OUTER JOIN and FULL JOIN are the same.

FULL OUTER JOIN Syntax

    SELECT column_name(s)
    FROM table1
    FULL OUTER JOIN table2
    ON table1.column_name = table2.column_name
    WHERE condition;

Note: FULL OUTER JOIN can potentially return very large results-sets!

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/201498f8-a23a-4218-8f3d-7057f0dc6591)


Database Example: Customers Table and Orders Table

Customers Table

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/794f6116-9669-4a9e-896c-daa9a1dc058c)


Orders Table

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/fb4aa8b0-f6ad-40f5-a1bb-c797919cee03)


Example: 

    SELECT Customers.CustomerName, Orders.OrderID
    FROM Customers
    FULL OUTER JOIN Orders 
    ON Customers.CustomerID=Orders.CustomerID
    ORDER BY Customers.CustomerName;

A selection from the result set may look like this:

Note: The FULL OUTER JOIN keyword returns all matching records from both tables whether the other table matches or not. So, if there are rows in "Customers" that do not have matches in "Orders", or if there are rows in "Orders" that do not have matches in "Customers", those rows will be listed as well.

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/ffd0ff22-5c08-4cfb-a8af-e9311ea89b0b)


### SQL Self Join

A self join is a regular join, but the table is joined with itself.

Self Join Syntax

    SELECT column_name(s)
    FROM table1 T1, table1 T2
    WHERE condition;

T1 and T2 are different table aliases for the same table.

Database Example: Customers Tables

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/1b65543d-5497-49c4-b915-768432ddbda0)


Example: 

The following SQL statement matches customers that are from the same city: 

    SELECT A.CustomerName AS CustomerName1, B.CustomerName AS CustomerName2, A.City
    FROM Customers A, Customers B
    WHERE A.CustomerID <> B.CustomerID
    AND A.City = B.City
    ORDER BY A.City;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/863cb0e3-cc61-426c-b955-e95c032952c8)
