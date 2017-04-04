### Relationships

#### One to One
* Have two tables. 
* Both of these tables will have one to one mapping. 
* Transaction will be the primary table and we will be using Foreign Key in other table for one-to-one mapping.

DEMO

#### One to Many
* One to many mapping means that one row in a table can be mapped to multiple rows in another table.

DEMO

### Many to Many
* Many-to-Many mapping is usually implemented in database using a Join Table. For example we can have Employee and meeting and Employee_Meeting table for many-to-many mapping. Every Employee can have multiple Meeting and every Meeting can have multiple employee, so we have a many to many mapping here.

DEMO

## Relationships
* Child class when hibernated may hold all non-transiant information avaiable from parent to be mapped to database

DEMO

