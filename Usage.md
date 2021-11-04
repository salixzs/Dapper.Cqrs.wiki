# Usage

After [Setting up](Setup) database access functionalities with application, developers just have to do two things to be able to work with database data:

* Inject `ICommandQueryContext` into business logic classes, which should make calls to database
* Create either `IQuery` or `ICommand` implementation class(es) and use them in business logic.

## DB access
When you have to get to database from your class method, inject `IQueryCommandContext` into your class (constructor), like this:

```csharp
public class SampleLogic : ISampleLogic
{
    private readonly ICommandQueryContext _db;
    
    // Constructor
    public SampleLogic(ICommandQueryContext db) => _db = db;
}
```
Injected object provides easy way to execute created `IQuery` and `ICommand` implementations, ensuring they are executed to database using transaction - all scoped to one business operation (through IoC scoped registration)

Due to scoped container registration, injecting the `ICommandQueryContext` into many logic classes and then using these class method calls (with DB access) from some Façade (e.g. ASP.NET controller action) - the same database connection and transaction is reused for all these calls in all classes.

## Querying data
After you get `ICommandQueryContext` object in your class, in your methods you can execute Queries.
```csharp
public async Task<IEnumerable<SampleData>> GetAll(int refId)
{
    var sampleData = await _db.QueryAsync(new SampleQuery(refId));
    var anotherData = await _db.QueryAsync(new AnotherQuery());
}
```

There can be one or many queries (and commands) executed, using `ICommandQueryContext`. Context makes sure they are all executed, using the same database connection and within same transaction.

See [IQuery documentation](IQuery.md) on how to create Query classes.

## Modifying data

is done executing command classes with `ICommandQueryContext`:

```csharp
public async Task RemoveTree(int treeId)
{
    await _db.ExecuteAsync(new TreeBranchesDelete(treeId));
    await _db.ExecuteAsync(new TreeDelete(treeId));
    await _db.ExecuteAsync(new AuditCreate(treeId));
}
```

See [ICommand documentation](ICommand.md) on how to create ICommand classes.