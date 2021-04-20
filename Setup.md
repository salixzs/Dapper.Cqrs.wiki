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

Only `ICommandQueryContext` needs to be used by application code (injected). The other two are used (chained) by this `CommandQueryContext`.


#### Microsoft.Extensions.DependencyInjection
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
This instance is used by `DatabaseSession` (below) and should not be used directly by application code.

#### MS SQL
```csharp
// connectionString = get string from configuration
// logger = instance of ILogger<DatabaseContext>()
ioc.AddScoped<ImsSqmContext, DatabaseContext>(c => new DatabaseContext(connectionString, logger));
```

### IDatabaseSession
Interface comes from Abstractions package, whereas its implementation is database engine specific, so is in the other package. There are no parameters required, just this registration.
This instance is used by `CommandQueryContext` (below) and should not be used directly by application code.

It contains standard date retrieval and manipulation methods used in `Execute` method for `IQuery` and `ICommand` implementations, like:

* Query, QueryAsync
* QueryFirstOrDefault, QueryFirstOrDefaultAsync
* Execute, ExecuteAsync

#### MS SQL
```csharp
ioc.AddScoped<IDatabaseSession, SqlDatabaseSession>();
```

### ICommandQueryContext
Full abstraction of database engine (the same for any), so both interface and implementation are located in Abstractions package.
This is actual functionality developers will use in building application. This interface then should be injected into classes, which uses database access to get and to modify data.

Actual database connection is not opened until first query/command is getting executed, so if you have code/method in class without need of DB calls - database connection is not created/open at all, even when used as dependency in this class.

Contains these functionalities:

* Query, QueryAsync
* Execute, ExecuteAsync
* Transaction manipulation (Commit/Rollback)

#### MS SQL
```csharp
ioc.AddScoped<ICommandQueryContext, CommandQueryContext>();
```

# Using without DI
... is generally not recommended due to many reasons.

This means each time you are creating entire chain of dependencies manually and should dispose them correctly manually as well.

```csharp
// create ILogger objects as described in Microsof documentation.
using (db = new DatabaseContext(connectionString, dbLogger)
{
    var sess = new SqlDatabaseSession(db, sessLogger);
    var cqrs = new CommandQueryContext(sess);

    var data = cqrs.Query(new SampleQuery(refId));
} // Commits transaction, Closes connection
```
