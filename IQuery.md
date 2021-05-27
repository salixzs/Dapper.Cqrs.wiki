# IQuery implementations

Actual data retrieval SQL statements should be wrapped into IQuery interface implementation classes. This ensures immutability of given parameters for query and standard way on how to find all SQL queries within application.

* [Properties](#properties)
* [Methods](#methods)
* [Samples](#entire-query-samples)
* [Base class](#baseclass)


These interface demands must be implemented:
### Properties

#### `string SqlStatement { get; }`
*`IQueryValidator` demand.*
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
*`IQueryValidator` demand.*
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
*`IQueryValidator` demand.*
Method which can be called by some validation logic where you can write code to validate `SqlStatement`. In case if something being invalid:
```csharp
throw new DatabaseStatementSyntaxException(result, this.SqlStatement);
```
Leave empty if you do not require any validation.

## Entire Query samples
Although it is strongly encouraged to use Query base classes (see topic below), here are few samples on how to implement `IQuery` interface directly.

```csharp
// Simplest, almost empty implementation
public sealed class GetAllRecordsQuery : IQuery<IEnumerable<SampleData>>
{
    public string SqlStatement => "SELECT * FROM SampleDataTable";
    public async Task<IEnumerable<SampleData>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement);
    public IEnumerable<SampleData> Execute(IDatabaseSession session)
            => session.Query<SampleData>(this.SqlStatement);
}

// With parameter
public sealed class GetNamesByRefIdQuery : IQuery<IEnumerable<string>>
{
    private readonly int _id;
    public GetNamesByRefIdQuery(int id) => _id = id;
    
    public string SqlStatement => "SELECT Name FROM Table WHERE FkId = @RefId";
    public object Parameters => new { RefId = _id };
    public async Task<IEnumerable<string>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement, this.Parameters);
    public IEnumerable<string> Execute(IDatabaseSession session)
            => session.Query<SampleData>(this.SqlStatement, this.Parameters);
}

// With IQueryValidator implementation 
public sealed class GetNamesByRefIdQuery : IQuery<IEnumerable<string>>, IQueryValidator
{
    private readonly int _id;
    public GetNamesByRefIdQuery(int id) => _id = id;
    
    public string SqlStatement => "SELECT Name FROM Table WHERE FkId = @RefId";
    public object Parameters => new { RefId = _id };
    public async Task<IEnumerable<string>> ExecuteAsync(IDatabaseSession session)
            => await session.QueryAsync<SampleData>(this.SqlStatement, this.Parameters);
    public IEnumerable<string> Execute(IDatabaseSession session)
            => session.Query<SampleData>(this.SqlStatement, this.Parameters);
    public void Validate(IDatabaseSession session)
    {
        // Your validation logic here
    }
}
```

## BaseClass (MsSqlQuery*Base)
For MS SQL Server there are two base classes provided in Abstractions package, which are covering most of the interface requirements, so your query classes can be much more slim with less boilerplate code:

* `MsSqlQuerySingleBase` — to be used when query is intended to retrieve single record or single value from database.

* `MsSqlQueryMultipleBase` — to be used when query is intended to retrieve multiple records or values (`IEnumerable<T>`) from database.

It provides default Execute and ExcuteAsync methods. As it implements also `IQueryValidator`, SQL statement validation method is containing logic required for that purpose. (See [Testing](Testing)). As testing also requires `SqlStatement` and `Parameters` properties, when using this base class for implementation - put `override` for these properties.

```csharp
// Your implementation becomes much less boilerplate:
public sealed class GetAllRecordsQuery : MsSqlQueryMultipleBase<SampleData>
{
    public override string SqlStatement => "SELECT * FROM SampleDataTable";
    // No parameters needed, so Parameters property can be omitted.
}

public sealed class GetNamesByRefIdQuery : MsSqlQueryMultipleBase<string>
{
    private readonly int _id;
    public GetNamesByRefIdQuery(int id) => _id = id;

    public override object Parameters => new { RefId = _id };
    public override string SqlStatement => "SELECT Name FROM Table WHERE FkId = @RefId";
}

public sealed class SampleDataByIdQuery : MsSqlQuerySingleBase<SampleData>
{
    private readonly int _objectId;
    public SampleDataByIdQuery(int objectId) => _objectId = objectId;

    public override object Parameters => new { id = _objectId };
    public override string SqlStatement => @"
        SELECT Field1, Field2
          FROM SampleDataTable
         WHERE Id = @id";
}
```

## Base class overrides
There is already overrides for properties `SqlStatement` and `Parameters` properties used in your implementations.

Same way you can override `Execute` method to add or change logic there:

```csharp
public override object Parameters => _dbObject;

public override async Task<int> ExecuteAsync(IDatabaseSession session)
{
    // Modify something in passed in Parameters
    _dbObject.DateModified = DateTime.Now;

    // Issue additional Command for some logging in database (beware - tests are not checking inline statements!)
    await session.ExecuteAsync("INSERT INTO Log (statement) VALUES (@stt)", new { stt = "insert new data" });

    return await session.ExecuteAsync<int>(this.SqlStatement, this.Parameters);
    // - or - return await base.ExecuteAsync(session);
}

```