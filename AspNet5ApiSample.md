# Sample solution

[Repository](https://github.com/salixzs/Dapper.Cqrs/tree/main/Samples/AspNetCore5Api) includes sample solution to show package usage in real application. 

Sample is API backend, written using ASP.NET (on .Net 5) and using [Chinook database](https://github.com/cwoodruff/ChinookDatabase). Sample includes [Swagger/SwaggerUI](https://swagger.io/tools/swagger-ui/) to be able to see actual results of API calls.

To run it locally, first take [Chinook database SQL Server AutoIncrement script](https://github.com/cwoodruff/ChinookDatabase/blob/master/Scripts/Chinook_SqlServer_AutoIncrementPKs.sql) and create database by executing it on some SQL Server (localDB) where you have it available.

In solution these configuration files needs to be updated with actual connection string to your database:
* Sample.AspNet5Api -> appsettings.json
* Sample.AspNet5Api.Database.Tests -> testsettings.json

Sample is split into several projects to make it more real-life (not overly simplistic).
![Solution project structure](SampleSolution.png)

### Sample.AspNet5Api "frontend"
Is standard ASP.NET API application, which just provides API endpoints to invoke internal functionalities for data reading and writing to backend database. It does very little in regards to Dapper.Cqrs package functionality, except registers its objects with Dependency Injection container (services) in `DependenciesSetup.cs` file. 

It contains code to set up itself, logging, Swagger and configuration file reading as any normal API would do.

All endpoints are defined in "Services" folder - these are ASP.NET Controllers, which does nothing except calling business logic classes in its own project.

API knows only about Business Logic and Domain objects (calls them, uses them) - it is not (should not be) aware about database access approach used further in application.

### Sample.AspNet5Api.Domain
Contains Domain objects (as in DDD), which are simple POCO classes describing data, passed between API consumer and database. Here it is a bit simplistic. Normally you would separate API endpoint data contracts and Database data objects, so they do not impact one-another (and create mapping between them in business logic).

### Sample.AspNet5Api.Logic
Is bread-and-butter for application, knowing about all its parts (except API frontend), including how to work with database. There are business logic classes, dealing with certain DDD objects and their creating/changing/updating/removing from any source or target systems and components.

These logic classes should get `ICommandQueryContext` injected and then used in their methods to read and write data to database.

### Sample.AspNet5Api.Queries
Is separated out project, containing all `IQuery` implementations. It is not mandatory to separate it out of Logic project, just for making obvious they can be separated and makes solution cleaner and less coupled (removing Dapper.CQRS would require only removing these special projects... and changing logic classes to utilize any other approach).

### Sample.AspNet5Api.Commands
Is separated out project, containing all `ICommand` implementations. As with Queries - it also could be a part of Logic project itself. Separated out just to demonstrate possibility for making solution cleaner.

### Sample.AspNet5Api.Database.Tests
Is test project, using Dapper.Cqrs.Testing NuGet package to do testing of artifacts, created based on Dapper.Cqrs package.


## Request Flow
When API receives request, it gets in API "frontend" through its components into specific Services Controller method (action) by specified Route (Controller method attribute in this sample case). 

Then it is passed by controller method to respective business logic class method to fulfill its business logic.

As part of business logic, in logic class method we can call database, using injected Cqrs object to read data or write data multiple times as needed.

When business logic method completes all its work, it returns prepared resulting data, expected by API caller and returns to Services controller, which again is returned back to caller, serialized as needed (and defined in API itself).