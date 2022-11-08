## Best practices from code context
  
- Always use full explicit and specific contextual word names on declarations on any type and in english language.
  - Examples, _We are working in a **Customer** entity model context_:
    - **Please do** -> **CustomerName** (This is over descriptive as it should be)
    - Please don't do -> CustName (Cust WHAT?!), Name (Name WHAT?!)

- Always use Pascal case on namespaces, classes, interfaces and on public and or inherited methods and/or properties.
  - Examples:
    - **AwesomeNameSpaceName**
    - **AwesomeClassName**
    - **IAwesomeInterface**
    - **AwesomeMethod**
    - **AwesomeProperty**
 
For more info or details follow this link [Code Conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)

## Best practices from database design and context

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

- Be wise on your primary key datatype, sql works faster with numeric identifiers but identifiers on sql ends if they reach the max value they can hold otherwise 
  - _Use nvarchar or varchar (depending on sql engine) type for primary key base columns for a unexpected reach of the table records_

- Use 2^N for specifying characters max length, example: 1,2,4,8,16,32,64,128,256,512,... if the length is not fixed.

- _Don't use integer base columns as primary key and even less use auto increment **unless**_:
  - Is a table reference for managing states, status, codes, etc. 
  - You will use an enum for this in your code model.
  - You understand it will not hit the max integer value and you will be monitoring reach limits to move the data to a another history storage.

- _Never do 1-1 foreign key relationships:_:
  - It's better to apply the condition yourself. 
  - If you api requirements changes to multiple your design will break.
  - If api requirements changes from 1-1 to 1-n then you will just need to comment the condition you made to be 1-1 (cake!).

- Composite key entities are not supported and should not be used.
  - It's better to apply the condition yourself since composite keys have a max combination key length.

- **You can or may exclude the users account table from all relations**, why?
  - _It's not practical for every table created that has a reference to the Users in system alter the UsersAccounts table._
  - UsersAccounts table may be separated from the current working database.
  - On a single sign on application you may never have a UsersAccounts table.
  - User info should exists in the context of the application session we just need to chain down the UserId.

- Foreign keys column reference names should be the same as our parent table primary key.
  - **Please do** -> **CustomerId** on table that hold a reference.
  - Please don't do -> CustomerIdFk, CustomerIdReference, etc (unless the table has a recursive reference).

- **All tables should hold this columns declarations since OneLineTool manage them for you out of the box:**
  - **CreatedBy** - The user that created the record.
  - **Created or CreatedOn** - The datetime of the record creation.
  - **LastModifiedBy? or ModifiedBy?** - The last user that modified the record.
  - **LastModified? or ModifiedOn?** - The datetime of the record last modification.
  - **RecordRevisions? or Revisions?** - The times the records have been modified.
  - **IsDeleted?** - Allows us to perform a soft delete or undelete to the record.

## Best practices from web server/api context

- What resides in a entity or service should reside and live on the same entity or service.
  - Don't do implementations of other entities or servicee inside another entity or service, this is a horrible painful approach.
- Mix dependents entities operations in a scoped manner inside the parent entity calling the method of the child with the operation we should execute.

## Best practices from client side context
- Always try to go on a responsive/mobile first approach but this does not applies for all major cases.
  - Administrative application uses tables and mostly high data volume management/exchange applications.
- But if you think in a more simple manner tables are not always the best way to go.
- You can have beautiful cards on your entire application and still work better than a table but user seems to like and behave more better with tables on desktop devices.
- Always think your data views and how its easier for the user in x, y ,z device:
  - OneLine tool do 5 data view for you:
    - Details view
    - Form view
    - Table view
    - List view
    - Cards view
      - You just need to modify them and make it friendly to the users.
      - The default behaviour of OneLine Tool is table view for desktop and list view for table and mobile devices.
- Provide good and concise user navigation in one place.
  - Don't do top bar and sidebar together with lot of links.
    - Users gets confused and loses them self navigating the applications.
  - Top bar with links on desktop seems better for users and sidebar for mobile devices. 
  - Navigation should be accesible at all times.
- OneLine tool provides a simple sidebar and top bar with the name/logo of the app and a button to open the sidebar, that's it, simple.
  - The navigation menu from OneLine Tool is totally hierarchical as well the entity CRUD operations within parent and child relationship.