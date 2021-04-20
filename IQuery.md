# IQuery implementations

Actual data retrieval SQL statements should be wrapped into IQuery interface implementation classes. This ensures immutability of given parameters for query and standard way on how to find all SQL queries within application.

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
