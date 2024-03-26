# The SQL SELECT INTO Statement

The SELECT INTO statement copies data from one table into a new table.

SELECT INTO Syntax

Copy all columns into a new table:

    SELECT *
    INTO newtable [IN externaldb]
    FROM oldtable
    WHERE condition;

Copy only some columns into a new table:

    SELECT column1, column2, column3, ...
    INTO newtable [IN externaldb]
    FROM oldtable
    WHERE condition;

The new table will be created with the column-names and types as defined in the old table. You can create new column names using the AS clause.

**SQL SELECT INTO Examples**

The following SQL statement creates a backup copy of Customers:

    SELECT * INTO CustomersBackup2017
    FROM Customers;

The following SQL statement uses the IN clause to copy the table into a new table in another database:

    SELECT * INTO CustomersBackup2017 IN 'Backup.mdb'
    FROM Customers;

The following SQL statement copies only a few columns into a new table:

    SELECT CustomerName, ContactName INTO CustomersBackup2017
    FROM Customers;

The following SQL statement copies only the German customers into a new table:

    SELECT * INTO CustomersGermany
    FROM Customers
    WHERE Country = 'Germany';

The following SQL statement copies data from more than one table into a new table:

    SELECT Customers.CustomerName, Orders.OrderID
    INTO CustomersOrderBackup2017
    FROM Customers
    LEFT JOIN Orders 
    ON Customers.CustomerID = Orders.CustomerID;

Tip: SELECT INTO can also be used to create a new, empty table using the schema of another. Just add a WHERE clause that causes the query to return no data:

    SELECT * INTO newtable
    FROM oldtable
    WHERE 1 = 0;


# The SQL INSERT INTO SELECT Statement

The INSERT INTO SELECT statement copies data from one table and inserts it into another table.

The INSERT INTO SELECT statement requires that the data types in source and target tables match.

Note: The existing records in the target table are unaffected.

INSERT INTO SELECT Syntax

Copy all columns from one table to another table:

    INSERT INTO table2
    SELECT * FROM table1
    WHERE condition;

Copy only some columns from one table into another table:

    INSERT INTO table2 (column1, column2, column3, ...)
    SELECT column1, column2, column3, ...
    FROM table1
    WHERE condition;


### Demo Database: Customers Table and Suppliers Table

Customers Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/e51ae8c3-bda7-45be-b9a3-595aeb563306)

Suppliers Table: 

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/3dc6135e-b4e2-49bd-8df2-23810fc9b03b)

**SQL INSERT INTO SELECT Examples**

Copy "Suppliers" into "Customers" (the columns that are not filled with data, will contain NULL):

    INSERT INTO Customers (CustomerName, City, Country)
    SELECT SupplierName, City, Country FROM Suppliers;
    
Copy "Suppliers" into "Customers" (fill all columns):

    INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
    SELECT SupplierName, ContactName, Address, City, PostalCode, Country FROM Suppliers;

Copy only the German suppliers into "Customers":

    INSERT INTO Customers (CustomerName, City, Country)
    SELECT SupplierName, City, Country FROM Suppliers
    WHERE Country='Germany';

# The SQL CASE Expression

The CASE expression goes through conditions and returns a value when the first condition is met (like an if-then-else statement). So, once a condition is true, it will stop reading and return the result. If no conditions are true, it returns the value in the ELSE clause.

If there is no ELSE part and no conditions are true, it returns NULL.

CASE Syntax

    CASE
        WHEN condition1 THEN result1
        WHEN condition2 THEN result2
        WHEN conditionN THEN resultN
        ELSE result
    END;


### Demo Database: OrdersDetails Table:

### SQL CASE Examples:

The following SQL goes through conditions and returns a value when the first condition is met:

    SELECT OrderID, Quantity,
    CASE
        WHEN Quantity > 30 THEN 'The quantity is greater than 30'
        WHEN Quantity = 30 THEN 'The quantity is 30'
        ELSE 'The quantity is under 30'
    END AS QuantityText
    FROM OrderDetails;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/f62abd64-742d-4efc-81d8-c8126f55b17f)


The following SQL will order the customers by City. However, if City is NULL, then order by Country: 

Example: 

    SELECT CustomerName, City, Country
    FROM Customers
    ORDER BY
    (CASE
        WHEN City IS NULL THEN Country
        ELSE City
    END);

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/eb4a69a4-9a19-491a-b227-e5ac9d4d252d)
