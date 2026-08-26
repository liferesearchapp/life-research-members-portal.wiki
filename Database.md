# Schema

The database schema is slowly integrating the previous schema used by the LIFE Research Institute, with some modifications.

Here is the new schema for **Members** :

[[images/sql-schema-1.png|SQL Schema 1]]

The schema for **Partners**

[[images/partnership.png|SQL Schema 2]]

The schema for **Products**

[[images/product.png|SQL Schema 3]]

The schema for **Grants**

[[images/grant.png|SQL Schema 4]]

The schema for **Events**

[[images/event.png|SQL Schema 5]]

The schema for **Supervisions**

[[images/supervision.png|SQL Schema 6]]

The database also contains a table named `legacy` which was used as a staging area for porting data from the other database to this one.

## Tables added since these diagrams were drawn

The diagrams above predate multi-institute support and later work, so they do not show the
following. The schema itself —
[`prisma/schema.prisma`](https://github.com/liferesearchapp/life-research-members-portal/blob/main/prisma/schema.prisma),
currently **55 models** — is the authoritative version.

| Table | Purpose |
|---|---|
| `institute` | The tenant. Grants, events and supervisions belong to exactly one; members, products and organizations can belong to several. |
| `memberInstitute`, `productInstitute`, `organizationInstitute` | The join tables that make those three shared across institutes. |
| `instituteAdmin` | Administrative rights, keyed by **`accountId` + `instituteId`**. It previously hung off `memberId`; that was decoupled, so an institute admin no longer has to be a member. See [[Authentication\|Authentication]]. |
| `instituteMembershipInvitation` | Invitations to join an institute, with pending / accepted / rejected state, so an admin cannot unilaterally attach an existing account to their institute. |
| `instituteTopic` | Which grant topics an institute has enabled, with an `is_active` flag. |

Two things follow from the two-tier ownership that are easy to get wrong when writing a query:

- **A count of shared entities is not a sum over institutes.** A product belonging to three
  institutes is one product, and adding per-institute counts double-counts it.
- **Never `count()` with a relation filter on a composite-key model** under Prisma 4 + SQL Server.
  It emits a tuple `IN` that SQL Server rejects (error 4145). Aggregate from the single-primary-key
  side instead; `src/reporting/scripts/probe-prisma.ts` re-checks this if Prisma is upgraded.

For creating these diagrams, [DrawSQL](https://drawsql.app/) is a good tool, although there is a limit to the number of tables you can draw in the free tier. Drawing the diagram is very helpful when designing relationships.

Note that **Database Diagrams** can be also generated using **Microsoft SQL Server Management Studio** by adding the desired relations:

[[images/smss-schema.png|SQL Schema 7]]

# Azure SQL Server

This application is using an SQL Server hosted by Azure. To manage the database, login to the [Azure Portal](https://azure.microsoft.com/en-us/get-started/azure-portal) and select _SQL Databases_, there you will see a list of databases you have access to. Clicking on a database will bring you to the management interface.

Take note of the server name, something like `life-server.database.windows.net`. This will be needed to connect a management tool to the server.

The database password is only visible when it is first created, however it can be reset at this interface. You can also get the connection string here, which is necessary for the app to connect.

If making a new database, ensure the _Compute and Storage_ setting is set to _DTU based purchasing model_ -> _basic_ to minimize cost.

# Connect with Power BI

> **Superseded for reporting.** The portal now reports on its own data — see [[Reporting|Reporting]]
> — so Power BI is no longer needed to answer the questions this section was written for, and the
> figures it produced for products, grants and supervisions were inflated by join multiplication
> ([[Power BI Dashboard|Power-BI-Dashboard]] explains). The steps below remain valid if you want to
> connect a BI tool for ad-hoc analysis; treat them as "how to attach a read-only client", not as
> the reporting path.

1. Open Power BI Desktop, click "**Home -> Get Data -> More**". Then, click "**Azure -> Azure SQL Database -> Connect**".

<img src="https://github.com/Hairong-Xu/life-research-members-portal/assets/149320956/338fe12e-610b-43a3-a3a3-0c183c18b25a" width="650" >


2. Enter the Server and Database information. Click "OK".

* **Server:** `life-app-server.database.windows.net:1433`
* **Database (Vercel):** `lri-database`

<img src="https://github.com/Hairong-Xu/life-research-members-portal/assets/149320956/e400d4c6-30c0-44fc-993f-3f7286a892aa" width="650" >


3. Enter the Username and Password.

* **Username:** `liferesearchapp@life-app-server`
* **Password:** `[for security concerns, please contact damyot@uottawa.ca or hairong_xu@outlook.com]`

<img src="https://github.com/Hairong-Xu/life-research-members-portal/assets/149320956/b96f3621-8110-42e0-8786-a5a07e77deb2" width="650" >


4. You will be able to see all the tables and the relationships.

<img src="https://github.com/Hairong-Xu/life-research-members-portal/assets/149320956/725bb23c-948c-4ca4-b3f1-2777cd1ddb1d" width="650" >


# Editing The Database (SSMS)

You can edit the database using any SQL management tool, [SQL Server Management Studio (SSMS)](https://learn.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-ver16) is suggested.

To connect to the SQL server using SSMS, simply enter the server name, username, and password.

[[/images/ssms-login.png|SSMS Login]]

Once connected, expand the server -> Databases -> life-database -> Tables to see all tables in the database.

You can always execute SQL queries on the database using the _New Query_ button.

Right clicking on a table will allow you to edit the design, select the top 1000 rows, or edit the top 200 rows. [These numbers can be adjusted to allow you to edit larger tables](https://blog.discountasp.net/how-to-change-the-default-value-of-select-top-rows-in-sql-server-management-studio/).

[[/images/ssms-right-click.png|SSMS Right Click]]

Selecting _New Table_ will bring you to the design GUI.

The table's name can be changed on the far right.

You can add columns and their types in the main work area.

## Primary Key

To make a column into an auto incrementing primary key, right click the column and select _Set Primary Key_.

Then locate _Identity Specification_ -> _(Is Identity)_ at the bottom of the screen and change to _Yes_.

[[/images/ssms-new-table.png|SSMS New Table]]

## Foreign Key

To assign a column as a foreign key, right click the column and select _Relationships_.

In the popup, select _Add_.

Rename the constraint using the form FK_this_table_that_table to indicate the two connected tables.

Click the ellipsis next to _Tables And Columns Specifications_.

On the left, select the table you want this key to link to, then the specific column name.

On the right, leave the table as it is and just select the foreign key column.

Finally, set appropriate Delete and Update rules for when the foreign key is deleted from the other table. These values will be different depending on the specific relationship.

[[/images/ssms-fk-1.png|SSMS Foreign Key]]

## Unique Key

To ensure a column contains a unique value, you can add a Unique Constraint by right clicking a column and selecting _Indexes / Keys_.

In the popup, change the _Type_ to _Unique Key_.

Change _Columns_ to the unique column, or to a group of columns to create a unique tuple.

Change the name to UK_this_table_unique_col to indicate it is a unique constraint on unique_col.

[[/images/ssms-uk-1.png|SSMS Unique Key]]

## Check Constraint

Sometimes we want to implement checks before allowing an operation to proceed.

For example, the `keyword` table has a check to ensure there are no more than 10 entries containing the same member_id, as a member can have a maximum of 10 keywords.

If we want to be able to perform a count in a check constraint, we'll need a Function.

We can just make a simple SQL query to produce a function that counts the number of instances in the keyword table given a member id.

We click _New Query_ to open the editor, input the following, then press _Execute_:

```sql
CREATE FUNCTION has_keyword_count(@member_id int)
RETURNS int
AS
BEGIN
	DECLARE @count int;
	SELECT @count = COUNT(member_id) FROM dbo.has_keyword WHERE has_keyword.member_id = @member_id
	RETURN @count
END
```

The Function can now be found under _Programmability_ -> _Functions_ -> _Scalar-valued Functions_.

Now to add the check constraint to a table, right click the table in design mode and select _Check Constraints_, then select _Add_.

We input the following into _Expression_

`has_keyword_count(member_id) <= 10`

Then give it a meaningful name like `CK_has_keyword_max_10`

Now the table will ensure there are no more than 10 keywords per member.

[[/images/ssms-ck.png|SSMS Check Constraint]]
