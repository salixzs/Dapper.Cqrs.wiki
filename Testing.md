# Testing

One of most important thing in developing any application is ability to do automated testing on its internals, being it unit-testing business logic or in this case - also being able to test data reads and writes to database.

Another aspect by using SQL statements as strings in code - ability to test them against database structure to validate whether they are still correct (does not get faulty due to unmatching code or database structure changes over time).

Dapper.Cqrs package family includes another package to help with these tasks - `Salix.Dapper.Cqrs.MsSql.Testing.XUnit`. 

Using this package (and judging by its long name), it expects few dependencies to be used as a test platform:
* MS SQL Server as target database engine
* [XUnit](https://xunit.net/) as test engine
* [MOQ](https://github.com/Moq/moq4/wiki/Quickstart) as mocking library (used internally)

Package provides many of necessary functionalities as helper classes and base classes to achieve testing all aspects of using Dapper.Cqrs approach more easily.

<hr/>
More detailed reading of different aspects in testing are in their own pages:

* [Testing IQuery SQL Statement validity](QueryTesting) (against real database)
* [Testing ICommand SQL Statement validity](CommandTesting) (against real database)
* [Testing database reads/writes](AssemblyTesting) (Assembly testing)
* [Abstracting database away in business logic unit-testing](UnitTesting)