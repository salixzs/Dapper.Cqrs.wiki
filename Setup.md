# Setting up
Using Dapper.CQRS requires few steps to set up before start using them.
* [Installing NuGet packages](#installing-nuget-packages)
* [Registering with DI](#registering-with-di)
* [Alternative] [Using without DI](#using-without-di)
* [Optional] [Explicit Transaction Close in ASP.NET](#explicit-transaction-close-in-aspnet)

## Installing NuGet packages

Depending on how you compose your solution packages needs to be added to projects in solution in this way for single business logic project:

![](package_reference_one_project.png)

When your solution is employing deeper separation of concerns into multiple projects, then adding nuget packages should follow this pattern:

![](package_reference_two_projects.png)

Or with even more separation:

![](package_reference_three_projects.png)


Currently there is only MS SQL package available for use to add to business logic project and installation is with either way you normally add a nuget package.
```
PM> Install-Package Salix.Dapper.Cqrs.MsSql -Version x.x.x
```
Adding database specific package also includes Abstractions package as implicit dependency, so no need to add it separately.

If your Query and Command classes are located in separate .Net projects (csproj), then they require only Abstraction package to be referenced as `IQuery` and `ICommand` interfaces and engine specific base class `IQuery` resides in this package.
```
PM> Install-Package Salix.Dapper.Cqrs.Abstractions -Version x.x.x
```

## Registering with DI
For DB access to work, there are few registrations to be added for your dependency injection IoC container.
Package database access interfaces needs to be scoped to one business operation. Business operation (Unit of Work) is one cycle of some work performed in one go. For example, if user edits some form in UI and presses "Save" button - all work, which needs to be done to save form data is one business operation. There could be multiple data queries and create/update/delete operations involved in one business operations. Then again - many times there can be only one query per one business operation (e.g. getting list of countries for UI selector).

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

Here MsSqlContext is registered with factory approach, so you have to have connection string available. Usually connection string is located in configuration (appsettings), so here it can be retrieved from it (IConfiguration, IConfigurationRoot or IOptions<> when using Microsoft.Extensions.Configuration package).

Also package uses Microsoft.Extensions.Logging dependency (ILogger interface) to emit logging statements for debugging, so it must be registered with container as well. This interface can be configured to be used with most popular packages of Serilog or NLog and others.

### IDbEngineSpecificContext
Both Interface and its implementation is found in database specific package (e.g. Salix.Dapper.Cqrs.MsSql). This registration requires at least database engine connection string (or connection object) to be passed during DbEngineContext construction.
For MS SQL database engine, it needs a connection string and typed ILogger instance to be passed for its constructor. 
This instance is used by `DatabaseSession` (below) and should not be used directly by application code.

#### MS SQL
```csharp
// connectionString = get string from configuration
// logger = instance of ILogger<DatabaseContext>()
ioc.AddScoped<IMsSqlContext, DatabaseContext>(c => new DatabaseContext(connectionString, logger));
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
Full abstraction of database engine (the same for all possible), so both interface and implementation are located in Abstractions package.
This is actual functionality developers will use in building application. This interface then should be injected into classes, which uses database access to get and to modify data.

Actual database connection is not opened until first query/command is getting executed, so if you have code/method in class without need of DB calls - database connection is not created/open at all, even when used as dependency in this class.

Contains these functionalities:

* Query, QueryAsync
* Execute, ExecuteAsync
* Transaction manipulation (Commit/Rollback) - not to be used normally.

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

# Explicit Transaction Close in ASP.NET
In ASP.NET applications/APIs, when dependency injection container is used to create database connection per-request, transaction is automatically committed and connection closed when request DI container is disposed after the request ends. 

However for fast sequential operations (Create+Read) sometimes it in noted, that first operation (Create) did not finished up committing its transaction so sequential read for the same data ends up in error or empty (as data is not committed yet). 

To remedy such behavior, you can add explicit transaction closing right before request is about to be finished without relying on DI container to do that.

For this purpose a simple middleware class can be created and put into request pipeline to do such task. Here is the code for such middleware class:

```csharp
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Salix.Dapper.Cqrs.MsSql;

namespace AspNet.Application
{
    /// <summary>
    /// Middleware handling timely SQL database connection closing with transaction Commit or Rollback (in case of Exception thrown)).
    /// </summary>
    public class DatabaseConnectionCloseMiddleware
    {
        private readonly RequestDelegate _next;

        /// Middleare constructor
        /// <param name="next">The next middleware component in HTTP request pipeline.</param>
        public DatabaseConnectionCloseMiddleware(RequestDelegate next) => _next = next;

        /// <summary>
        /// Mandatory Middleware method to implement.
        /// </summary>
        /// <param name="context">The HTTP context.</param>
        /// <param name="sqlContext">The SQL Server context (as Per-Request/Scoped object from DI).</param>
        public async Task Invoke(HttpContext context, IMsSqlContext sqlContext)
        {
            try
            {
                // Request comes in - pass it further to app logic
                await _next.Invoke(context);
                // Request is about to end here
                
                // This Commits transation and closes connection - all gracefully (see SqlContext class).
                sqlContext.Dispose();
            }
            catch (System.Exception)
            {
                // In case of thrown exception - first Rollback transaction gracefully,
                // then Dispose connection itself and rethrow exception so it is handled by upper global error handler.
                sqlContext.RollbackTransaction(true);

                // As transaction is NULL, only closes and disposes connection
                sqlContext.Dispose();
                throw;
            }
        }
    }
}
```

Then you register this middleware in `Startup.cs` file method `Configure` right after your error handler somewhere on top of the method contents.

```csharp
app.UseMiddleware<DatabaseConnectionCloseMiddleware>();
```