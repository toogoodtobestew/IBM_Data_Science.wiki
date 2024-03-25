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