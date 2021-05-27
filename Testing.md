# Testing

> It is about how you test *YOUR* application database access, not packages. Packages are covered with unit-tests and real database access assembly tests to ensure they work as expected.

One of most important thing in developing any application is ability to do automated testing on its internals, being it unit-testing business logic or in this case - also being able to test data reads and writes to database.

Another aspect by using SQL statements as strings in code - ability to test them against database structure to validate whether they are still correct (does not get faulty due to unmatching code or database structure changes over time).

Dapper.Cqrs package family includes another package to help with these tasks - `Salix.Dapper.Cqrs.MsSql.Testing.XUnit`. 

Using this package (and judging by its long name), it expects few dependencies to be used as a test platform:
* MS SQL Server as target database engine
* [XUnit](https://xunit.net/) as test engine
* [MOQ](https://github.com/Moq/moq4/wiki/Quickstart) as mocking library (used internally)

Package provides many of necessary functionalities as helper classes and base classes to achieve testing all aspects of using Dapper.Cqrs approach more easily.

## SQL Statement validation
For Testing package and MsSqlQueryBase/MsSqlCommandBase Validation method implementations there should be one very specific Function in target SQL database. Here is its script to create one in your database:
```sql
CREATE FUNCTION [dbo].[CheckSql]
(
    @tsql VARCHAR(4000),
    @parameterInfo VARCHAR(4000) NULL
)
RETURNS VARCHAR(1000)
AS
BEGIN
  DECLARE @Result VARCHAR (1000)

  IF EXISTS (
      SELECT 1
        FROM [sys].[dm_exec_describe_first_result_set] (@tsql, @parameterInfo, 0)
       WHERE [error_message] IS NOT NULL
         AND [error_number] IS NOT NULL
         AND [error_severity] IS NOT NULL
         AND [error_state] IS NOT NULL
         AND [error_type] IS NOT NULL
         AND [error_type_desc] IS NOT NULL
      )
    BEGIN
      SELECT @Result = [error_message]
        FROM [sys].[dm_exec_describe_first_result_set] (@tsql, @parameterInfo, 0)
       WHERE column_ordinal = 0
    END
  ELSE BEGIN
    SET @Result = 'OK'
  END
```
It uses SQL Server internal functionalities, which are used by SQL Management Studio when it validates SQL statements you write there.
Function receives your SQL Statement in IQuery/ICommand class together with parameter descriptions (Example: `"@Param INT, @Name VARCHAR(100)"`) and returns 'OK' if all is peachy or error message when something is wrong.

> `Salix.Dapper.Cqrs.MsSql.Testing` package contains `ICommand` class `CheckSqlFunctionCreateCommand`, which can create this function when invoked (See SampleApi solution).

<hr/>
More detailed reading of different aspects in testing are in their own pages:

* [Testing IQuery SQL Statement validity](QueryTesting) (against real database)
* [Testing ICommand SQL Statement validity](CommandTesting) (against real database)
* [Testing database reads/writes](AssemblyTesting) (Assembly testing)
* [Abstracting database away in business logic unit-testing](UnitTesting)