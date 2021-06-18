## From Code Context
  
- Always use full explicit and specific contextual word names on declarations on any type.
  - Examples, _We are working in a **Customer** entity model context_:
    - **Please do** -> **CustomerName** (This is over descriptive as it should be)
    - Please don't do -> CustName (Cust WHAT?!), Name (Name WHAT?!)

- Always use Pascal case on namespaces, classes, interfaces and on public and or inherited methods and/or properties.
  - Examples:
    - **AwesomeNameSpaceName**{ }
    - **AwesomeClassName**{ }
    - **IAwesomeInterface** { }
    - **AwesomeMethod**() { }
    - **AwesomeProperty**{ }
 
For more info or details follow this link [Code Convetions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)

## From Database Context

- Always use full explicit and specific contextual word names on declarations of database name, table names and table columns.
  - Examples, _We are working in a **Customer** table context_:
    - **Please do** -> **CustomerName** (This is over descriptive as it should be).
    - Please don't do -> CustName (Cust WHAT?!), Name (Name WHAT?!).
- _On column primary key declaration use the table name in singular with the suffix Id_. 
  - Example:
    - **CustomerId**

- Database names may or should be singular (Database may hold our application/service name).

- Table names should be plural.
  - **Please do** -> **Customers**.
  - Please don't do -> Customer, Cust, Custs, etc.

- Column names should be singular.

- _Apply all foreign keys and constraints to all tables_

- _Use nvarchar or varchar (depending on sql engine) type for primary key base columns_

- Use 2^N for specifying characters max length, example: 1,2,4,8,16,32,64,128,256,512,... if the length is not fixed.

- _Don't use integer base columns as primary key and even less use auto increment **unless**_:
  - Is a table reference for managing states, status, codes, etc. 
  - You will use an enum for this in your code model.

- _Never do 1-1 foreign key relationships:_:
  - It's better to apply the condition yourself. 
  - If you api requirements changes to multiple your design will break.
  - If api requirements changes from 1-1 to 1-n then you will just need to comment the condition you made to be 1-1 (cake!).

- **You can or may exclude the users account table from all relations**, why?
  - _It's not practical for every table created that has a reference to the Users in system alter the UsersAccounts table._
  - UsersAccounts table may be separated from the current working database.
  - On a single sign on application you may never have a UsersAccounts table.
  - User info should exists in the context of the application session we just need to chain down the UserId.

- Foreign keys column reference names should be the same as our parent table primary key.
  - **Please do** -> **CustomerId** on table that hold a reference.
  - Please don't do -> CustomerIdFk, CustomerIdReference, etc.

- **All tables should hold this columns declarations:**
  - **CreatedBy** - The user that created the record.
  - **Created or CreatedOn** - The datetime of the record creation.
  - **LastModifiedBy? or ModifiedBy?** - The last user that modified the record.
  - **LastModified? or ModifiedOn?** - The datetime of the record last modification.
  - **RecordRevisions? or Revisions?** - The times the records have been modified.
  - **IsDeleted?** - Allows us to perform a soft delete or undelete to the record.

## From Web Server Context

## From Client Side Context