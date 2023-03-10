# RDBMS
RDBMS stands for Relational Database Management System.

**Characteristics of a Relation:**
* Each relation has a unique name by which it is identified in the database.
* Relation does not contain duplicate tuples.
* The tuples of a relation have no specific order.
* All attributes in a relation are atomic, i.e., each cell of a relation contains exactly one value.
* A table is the simplest example of data stored in RDBMS.

SQL (Structured Query Language) is used to perform operations on the records stored in the database, such as updating records, inserting records, deleting records, creating and modifying database tables, views, etc.

# Datatypes
* Data types are used to represent the nature of the data that can be stored in the database table. 
* For example, in a particular column of a table, if we want to store a string type of data
* then we will have to declare a string data type of this column.

**Data types mainly classified into three categories for every database.**
* String Data types
* Numeric Data types
* Date and time Data types

### String Data types
**CHAR(Size)**                                
1. It is used to specify a fixed length string that can contain numbers, letters, and special characters. 
1. Its size can be 0 to 255 characters. Default is 1.

**VARCHAR(Size)**	                       
1. It is used to specify a variable length string that can contain numbers, letters, and special characters. 
1. Its size can be from 0 to 65535 characters.

**BINARY(Size)**	               
1. It is equal to CHAR() but stores binary byte strings. 
1. Its size parameter specifies the column length in the bytes. Default is 1.

**VARBINARY(Size)**	   
1. It is equal to VARCHAR() but stores binary byte strings. 
1. Its size parameter specifies the maximum column length in bytes.

**TEXT(Size)**	  
1. It holds a string that can contain a maximum length of 255 characters.

**TINYTEXT**	  
1. It holds a string with a maximum length of 255 characters.

**MEDIUMTEXT**	  
1. It holds a string with medium length.

**LONGTEXT**	  
1. It holds a string with larger length

**SET( val1,val2,val3,....)**	                    
1. It is used to specify a string that can have 0 or more values, chosen from a list of possible values. 
1. You can list up to 64 values at one time in a SET list.

### Numeric Data Types

**BIT(Size)**	
1. It is used for a bit-value type. 
1. The number of bits per value is specified in size. 
1. Its size can be 1 to 64. The default value is 1.

**INT(size)**	
1. It is used for the integer value. 
1. Its signed range varies from -2147483648 to 2147483647 

**INTEGER(size)**	
1. It is equal to INT(size).

**FLOAT(p)**	
1. It is used to specify a floating point number. 
1. MySQL used p parameter to determine whether to use FLOAT or DOUBLE. 
1. If p is between 0 to 24, the data type becomes FLOAT (). 
1. If p is from 25 to 53, the data type becomes DOUBLE().

**DOUBLE(size, d)**	
1. It is a normal size floating point number. 
1. Its size parameter specifies the total number of digits. 
1. The number of digits after the decimal is specified by d parameter.

**DECIMAL(size, d)**
1. It is used to specify a fixed point number. 
1. Its size parameter specifies the total number of digits. 
1. The number of digits after the decimal parameter is specified by d parameter. 
1. The maximum value for the size is 65, and the default value is 10. 
1. The maximum value for d is 30, and the default value is 0.

**DEC(size, d)**
1. It is equal to DECIMAL(size, d).

**BOOL**	
1. It is used to specify Boolean values true and false. 
1. Zero is considered as false, and nonzero values are considered as true.

### Date and Time Data Types

**DATE**	
1. It is used to specify date format YYYY-MM-DD. 
1. Its supported range is from '1000-01-01' to '9999-12-31'.

**DATETIME(fsp)**
1. It is used to specify date and time combination. 
1. Its format is YYYY-MM-DD hh:mm:ss. 
1. Its supported range is from '1000-01-01 00:00:00' to 9999-12-31 23:59:59'.

**TIMESTAMP(fsp)**	
1. It is used to specify the timestamp. 
1. Its value is stored as the number of seconds since the Unix epoch('1970-01-01 00:00:00' UTC). 
1. Its format is YYYY-MM-DD hh:mm:ss. Its supported range is from '1970-01-01 00:00:01' UTC to '2038-01-09 03:14:07' UTC.

**TIME(fsp)**	
1. It is used to specify the time format. 
1. Its format is hh:mm:ss. Its supported range is from '-838:59:59' to '838:59:59'

**YEAR**	
1. It is used to specify a year in four-digit format. 
1. Values allowed in four digit format from 1901 to 2155, and 0000.