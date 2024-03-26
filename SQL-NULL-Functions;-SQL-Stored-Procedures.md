# SQL NULL Functions

SQL IFNULL(), ISNULL(), COALESCE(), and NVL() Functions

Look at the following "Products" table:

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/98d0563f-1859-4480-afb3-458931264f98)

Suppose that the "UnitsOnOrder" column is optional, and may contain NULL values.

Look at the following SELECT statement:

    SELECT ProductName, UnitPrice * (UnitsInStock + UnitsOnOrder)
    FROM Products;

In the example above, if any of the "UnitsOnOrder" values are NULL, the result will be NULL.

Solutions

MySQL

The MySQL [IFNULL()](https://www.w3schools.com/sql/func_mysql_ifnull.asp) function lets you return an alternative value if an expression is NULL:

    SELECT ProductName, UnitPrice * (UnitsInStock + IFNULL(UnitsOnOrder, 0))
    FROM Products;

or we can use the [COALESCE()](https://www.w3schools.com/sql/func_mysql_coalesce.asp) function, like this:

    SELECT ProductName, UnitPrice * (UnitsInStock + COALESCE(UnitsOnOrder, 0))
    FROM Products;

# What is a Stored Procedure?

A stored procedure is a prepared SQL code that you can save, so the code can be reused over and over again.

So if you have an SQL query that you write over and over again, save it as a stored procedure, and then just call it to execute it.

You can also pass parameters to a stored procedure, so that the stored procedure can act based on the parameter value(s) that is passed.

Stored Procedure Syntax

    CREATE PROCEDURE procedure_name
    AS
    sql_statement
    GO;

Execute a Stored Procedure

    EXEC procedure_name;

Demo Database: Customers Table

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/d73a1d2a-ecd2-491b-930d-890bab713a2c)

Stored Procedure Example

The following SQL statement creates a stored procedure named "SelectAllCustomers" that selects all records from the "Customers" table:

    CREATE PROCEDURE SelectAllCustomers
    AS
    SELECT * FROM Customers
    GO;

Execute the stored procedure above as follows:

Example

    EXEC SelectAllCustomers;

### Stored Procedure With One Parameter: 

The following SQL statement creates a stored procedure that selects Customers from a particular City from the "Customers" table:

    CREATE PROCEDURE SelectAllCustomers @City nvarchar(30)
    AS
    SELECT * FROM Customers WHERE City = @City
    GO;

Execute the stored procedure above as follows:

Example

    EXEC SelectAllCustomers @City = 'London';


### Stored Procedure With Multiple Parameters

Setting up multiple parameters is very easy. Just list each parameter and the data type separated by a comma as shown below.

The following SQL statement creates a stored procedure that selects Customers from a particular City with a particular PostalCode from the "Customers" table:

    CREATE PROCEDURE SelectAllCustomers @City nvarchar(30), @PostalCode nvarchar(10)
    AS
    SELECT * FROM Customers WHERE City = @City AND PostalCode = @PostalCode
    GO;

Execute the stored procedure above as follows:

Example

    EXEC SelectAllCustomers @City = 'London', @PostalCode = 'WA1 1DP';