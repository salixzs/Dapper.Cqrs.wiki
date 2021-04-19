# Setting up
Using Dapper.CQRS requires few steps to set up before start using them.

## Installing NuGet packages
Your application project, which does actual database query/update work needs database engine specific package.
```
PM> TBD
```
If your Query and Command classes are located in separate projects, they require only Abstraction package to be referenced
```
PM> TBD
```

## Registering with DI
For DB access to work, there are few registrations to be added for your dependency injection IoC container.
Given interfaces needs to be scoped to one business operation (for ASP.NET = Scoped (per-request)).
Here is example of Microsoft.Extensions.DependencyInjection container (services).
```csharp
services.AddScoped<IMsSqlContext, DatabaseContext>(svc =>
    new DatabaseContext(
        svc.GetService<DatabaseConfiguration>().ConnectionString,
        svc.GetService<ILogger<DatabaseContext>>()));
services.AddScoped<IDatabaseSession, SqlDatabaseSession>();
services.AddScoped<ICommandQueryContext, CommandQueryContext>();
```

### IDbEngineSpecificContext
Both Interface and its implementation is found in database specific package (e.g. Salix.Dapper.Cqrs.MsSql). This registration requires at least database engine connection string to be passed during object construction, so there is a factory registration approach used.
For MS SQL database engine, it needs a connection string and typed ILogger instance to be passed for its constructor. 
In example above, connection string is taken from Configuration (loaded into strongly typed object to the same services) and ILogger factory to be working through services.

### IDatabaseSession
Interface comes from Abstractions package, whereas its implementation is database egine specific, so is in the other package. There are no parameters required, just this registration.

### ICommandQueryContext
This is actual functionality developers will use in building application. Both interface and implementation are located in Abstractions package. This interface then shold be injected into classes, which uses database access to get and to modify data.
