# Setting up
Using Dapper.CQRS requires few steps to set up before start using them.

## Installing NuGet packages
Your application .Net project (csproj), which does actual database data query and update needs database engine specific package.
Currently there is only MS SQL package available for use.
```
PM> Install-Package Salix.Dapper.Cqrs.MsSql -Version x.x.x
```

If your Query and Command classes are located in separate .Net projects (csproj), then they require only Abstraction package to be referenced as `IQuery` and `ICommand` interfaces and engine specific base class `IQuery` resides in this package.
```
PM> Install-Package Salix.Dapper.Cqrs.Abstractions -Version x.x.x
```

## Registering with DI
For DB access to work, there are few registrations to be added for your dependency injection IoC container.
Provided interfaces needs to be scoped to one business operation. Business operation (Unit of Work) is one cycle of some work performed in one go. For example, if user edits some form in UI and presses "Save" button - all work, which needs to be done to save form data is one business operation. There could be multiple data queries and create/update/delete operations involved in one business operations. Then again - many times there can be only one query per one business operation (e.g. getting list of countries for UI selector).

For ASP.NET API or Web application, business operation is also one request to Controller action. As ASP.NET normally employs Microsoft.Extensions.DependencyInjection package for its service injection, there are "Scoped" lifecycle available, which creates objects once per such request.
```csharp
services.AddScoped<IMsSqlContext, DatabaseContext>(svc =>
    new DatabaseContext(
        connectionString,
        svc.GetService<ILogger<DatabaseContext>>()));
services.AddScoped<IDatabaseSession, SqlDatabaseSession>();
services.AddScoped<ICommandQueryContext, CommandQueryContext>();
```

### IDbEngineSpecificContext
Both Interface and its implementation is found in database specific package (e.g. Salix.Dapper.Cqrs.MsSql). This registration requires at least database engine connection string (or connection object) to be passed during DbEngineContext construction.
For MS SQL database engine, it needs a connection string and typed ILogger instance to be passed for its constructor. 

### IDatabaseSession
Interface comes from Abstractions package, whereas its implementation is database engine specific, so is in the other package. There are no parameters required, just this registration.

### ICommandQueryContext
This is actual functionality developers will use in building application. Both interface and implementation are located in Abstractions package. This interface then should be injected into classes, which uses database access to get and to modify data.
