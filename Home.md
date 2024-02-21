# MYSQL SEQUENCE
1.A sequence in MySQL is an arrangement of integers generated in the ascending order (1, 2, 3, and so on) on specific demand.
2.Sequences are used in the databases to generate unique numbers.
3.Many applications require each row of a table to contain a distinct value, such as student roll number in student_table, employee numbers in HR, customer ID in CRM, etc. To fulfill this type of arrangement, we use sequences that provide an easy way to generate them.
4.MySQL does not provide any built-in function to create a sequence for a table's rows or columns.

## Create Sequence Using AUTO_INCREMENT
1.The simplest way for creating a sequence in mySql is by defining the column as AUTO_INCREMENT during table creation, which should be a primary key column.
We can create only one AUTO_INCREMENT column in each table, and the data type of this column is an integer. 
3.The AUTO_INCREMENT column should also have either PRIMARY or UNIQUE KEY indexing.
4.The AUTO_INCREMENT column must contain NOT NULL However, MySQL automatically adds the NOT NULL constraint to the column implicitly when we set the column as an AUTO_INCREMENT attribute.

The AUTO_INCREMENT column in MySQL contains the following attributes:

 1.The AUTO_INCREMENT column's starting value is 1. This column is always incremented by 1 when we omit its value in the INSERT statement or insert a 
   NULL
 2.We can use the LAST_INSERT_ID() function to get the last generated sequence number. However, we can also use the last insert ID for the subsequent 
   statements that should be unique across sessions.

 3.If we will insert a new row into a table along with specifying a value for the sequence column, then MySQL first checks it whether the specified 
   value has already existed or not. If it does not exist, it will insert the sequence number in the column; otherwise, issue an error. Again, if we 
   insert a value greater than the next sequence number, MySQL will use it as the starting sequence number. Now, MySQL will generate the next 
   sequencing value from the current sequence number. It is to note that it will create gaps in our sequence.

 4.If we update the AUTO_INCREMENT column's value that already exists by using the UPDATE statement, MySQL will issue a duplicate-key error if the 
   column stores only distinct value. If we update an AUTO_INCREMENT column with a value greater than the existing values, MySQL inserts the next 
   value of the last sequence number for the next row. For example, the AUTO_INCREMENT column's last sequence value is 3, and we want to update it 
   with 10, then the sequence number for the next row should be 4.

 5.If we want to delete the last inserted row using the DELETE statement, it is not necessary that MySQL will reuse the removed sequence number again 
   because it depends on the table's storage engine. For example, if we use the MyISAM table and remove the last insert Id that is 5, MySQL still 
   inserts the next sequence number as 6 for the new row.

