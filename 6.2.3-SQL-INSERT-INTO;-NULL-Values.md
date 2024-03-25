# SQL INSERT INTO Statement

The INSERT INTO statement is used to insert new records in a table. 

Syntax: 

It is possible to write the INSERT INTO Statement in two ways: 

1. Specify both the column names and the values to be inserted: 


       INSERT INTO table_name (column1, column2, column3, ...)
       VALUES (value1, value2, value3, ...);


2. If you are adding values for all the columns of the table, you do not need to specify the column names in the SQL query. However, make sure the order of the values is in the same order as the columns in the table. Here, the INSERT INTO syntax would be as follows:


       INSERT INTO table_name
       VALUES (value1, value2, value3, ...);


### Database Example: 
- Below is a selection from the Customers table used in the examples: 


![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/1034d753-91fd-41ea-ba54-0cdf5ae59372)


**Example:**


    INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
    VALUES ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway');


![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/980c9bdf-a7f0-4b32-94a4-c7e4b444dd7e)

Note: 
- Did you notice that we did not insert any number into the CustomerID field? The CustomerID column is an auto-increment field and will be generated automatically when a new record is inserted into the table. 


### Insert Data Only in Specified Columns

- It is also possible to only insert data in specific columns. 

The following SQL statement will insert a new record, but only insert data in the "CustomerName", "City", and "Country" columns (CustomerID will be updated automatically):


    INSERT INTO Customers (CustomerName, City, Country)
    VALUES ('Cardinal', 'Stavanger', 'Norway');


![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/76d10a21-7940-49f2-892e-0ca95a41d605)


### Insert Multiple Rows

It is also possible to insert multiple rows in one statement. To insert multiple rows of data, we use the same INSERT INTO statement, but with multiple values: 


**Example:** 


    INSERT INTO Customers (CustomerName, ContactName, Address, City, PostalCode, Country)
    VALUES
    ('Cardinal', 'Tom B. Erichsen', 'Skagen 21', 'Stavanger', '4006', 'Norway'),
    ('Greasy Burger', 'Per Olsen', 'Gateveien 15', 'Sandnes', '4306', 'Norway'),
    ('Tasty Tee', 'Finn Egan', 'Streetroad 19B', 'Liverpool', 'L1 0AA', 'UK');

Make sure you seperate each set of values with a comma ",".


![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/7d64c556-cc4c-4dee-99f1-203b04e79831)


# NULL Values

A field with a NULL value is a field with NO value. If a field is optional, it is possible to insert a new record or update a record without adding a value to this field. Then, the field will be saved a NULL value. 

- Note: A NULL value is different from a zero value or a field that contains spaces. A field with a NULL value is one that has been left blank during record creation!


### How to Test for NULL Values: 

It is not possible to test for NULL values with comparison operators, such as =, <, or <>.

We will have to use the IS NULL and IS NOT NULL operators instead.

**IS NULL Syntax**

    SELECT column_names
    FROM table_name
    WHERE column_name IS NULL;


IS NOT NULL Syntax: 

    SELECT column_names
    FROM table_name
    WHERE column_name IS NOT NULL;


### Database Example: Customers

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/aa8492d5-6060-4eed-bb60-23339110bb1d)


### The IS NULL Operator: 

The IS NULL operator is used to test for empty values (NULL values).

The following SQL lists all customers with a NULL value in the "Address" field: TIP: Always use IS NULL to look for NULL Values. 

    SELECT CustomerName, ContactName, Address
    FROM Customers
    WHERE Address IS NULL;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/882904f5-98eb-49aa-9858-888355d79955)


### The IS NOT NULL Operator: 

he IS NOT NULL operator is used to test for non-empty values (NOT NULL values).

The following SQL lists all customers with a value in the "Address" field:

    SELECT CustomerName, ContactName, Address
    FROM Customers
    WHERE Address IS NOT NULL;

![image](https://github.com/toogoodtobestew/IBM_Data_Science/assets/91233939/f55d21e2-2e64-46ef-b291-3a6d6f1b871a)
