# IQuery implementations

Actual data retrieval SQL statements should be wrapped into IQuery interface implementation classes. This ensures immutability of given parameters for query and standard way on how to find all SQL queries within application.

* [Properties](#properties)
* [Methods](#methods)
* [Samples](#entire-query-samples)
* [Base class](#baseclass)


These interface demands must be implemented:
### Properties

#### `string SqlStatement { get; }`
A string, containing actual SQL statement, which will be executed against database connection.

Examples:
```csharp
// Without parameters
public string SqlStatement => @"
SELECT AlbumId,
       ArtistId,
       Title
  FROM Album";
 
// With parameter (MS SQL)
public string SqlStatement => @"
SELECT AlbumId,
       ArtistId,
       Title
  FROM Album
 WHERE ArtistId = @id";
```

#### `object Parameters { get; }`
Prepares anonymous object for query, if it needs parameters. You can set it to null, if it is not required.

Examples:
```csharp
// No parameters needed
public object Parameters => null;

// Just some ID (@id)
public object Parameters => new { id = _objectId };

// More complex (@ParentId and @Name)
public object Parameters => new { ParentId = _objectId, Name = "Aero" };

// Strongly typed object (use its properties in SQL)
public object Parameters => _person;
```

### Methods
#### `Task<T> ExecuteAsync(IDatabaseSession session)`
Actual method for asynchronous approach called when SQL needs to be executed. Usually contains only `session` method call, passing `SqlStatement` and `Parameters` parameters, but can be extended as any normal method to include much more preparation and data manipulation as part of it.

If not used - implementation can be omitted.

Samples:
```csharp
// Getting many records without query parameters
public async Task<IEnumerable<Album>> ExecuteAsync(IDatabaseSession session)
    => await session.QueryAsync<Album>(this.SqlStatement);

// Getting one record
public async Task<Album> ExecuteAsync(IDatabaseSession session)
    => await session.QueryFirstOrDefaultAsync<Album>(this.SqlStatement, this.Parameters);
```

#### `T Execute(IDatabaseSession session)`
Actual method for synchronous approach called when SQL needs to be executed. Usually contains only `session` method call, passing `SqlStatement` and `Parameters` parameters, but can be extended as any normal method to include much more preparation and data manipulation as part of it.

If not used, implementation can be omitted.

Samples:
```csharp
// Getting many records without query parameters
public IEnumerable<Album> Execute(IDatabaseSession session)
    => session.Query<Album>(this.SqlStatement);

// Getting one record
public Album Execute(IDatabaseSession session)
    => session.QueryFirstOrDefault<Album>(this.SqlStatement, this.Parameters);
```

#### `void Validate(IDatabaseSession databaseSession)`
Method which can be called by some validation logic where you can write code to validate `SqlStatement`. In case if something being invalid:
```csharp
throw new DatabaseStatementSyntaxException(result, this.SqlStatement);
```
Leave empty if you do not require any validation.

## Entire Query samples
Here are given samples on several `IQuery` implementations from simplest to most complex.

```csharp
// Simplest, almost empty implementation
public sealed class GetAllRecordsQuery : IQuery<IEnumerable<SampleData>>
{
    public string SqlStatement => "SELECT * FROM SampleDataTable";
    public object Parameters => null;
    public async Task<IEnumerable<SampleData>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement);
    public IEnumerable<SampleData> Execute(IDatabaseSession session)
            => session.Query<SampleData>(this.SqlStatement);
    public void Validate(IDatabaseSession session) { }
}

// Simple, with parameter
public sealed class GetNamesByRefIdQuery : IQuery<IEnumerable<string>>
{
    private readonly int _id;
    public SampleQuery(int id) => _id = id;
    public string SqlStatement => "SELECT Name FROM Table WHERE FkId = @RefId";
    public object Parameters => new { RefId = _id };
    public async Task<IEnumerable<string>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement, this.Parameters);
    public IEnumerable<string> Execute(IDatabaseSession session)
            => session.Query<SampleData>(this.SqlStatement, this.Parameters);
    public void Validate(IDatabaseSession session) { }
}
```

## BaseClass
To avoid setting same things in `IQuery` implementations, you can create Base Class for actual classes to use and fill some things already, like empty `Validate()`, and setting `Parameters` to null and if using only `async` or only `sync` approach - set the other method to `NotImplementedException`.

```csharp
public abstract class QueryBase<T>
{
    public virtual object Parameters => null;
    public IEnumerable<T> Execute(IDatabaseSession session)
            => throw NotImplementedException("Sync methods should not be used!");
    public void Validate(IDatabaseSession session) { }
}

// Your implementation becomes less boilerplate:
public sealed class GetAllRecordsQuery : QueryBase<IEnumerable<SampleData>>, IQuery<IEnumerable<SampleData>>
{
    public string SqlStatement => "SELECT * FROM SampleDataTable";
    public async Task<IEnumerable<SampleData>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement);
}

public sealed class GetNamesByRefIdQuery : QueryBase<IEnumerable<string>>, IQuery<IEnumerable<string>>
{
    private readonly int _id;
    public SampleQuery(int id) => _id = id;
    public string SqlStatement => "SELECT Name FROM Table WHERE FkId = @RefId";
    public override object Parameters => new { RefId = _id };
    public async Task<IEnumerable<string>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement, this.Parameters);
}

```

### MsSqlQueryBase
For MS SQL Server there is such base class provided in Abstractions package - `MsSqlQueryBase`.
It provides all above (Exception on Sync Execute method). As it implements also SQL statement validation method (it is not empty) - it contains much more required for that purpose. (See [Testing](Testing)). As testing also requires `SqlStatement`, when using this base class - put `override` for this property when implement it in Query class.