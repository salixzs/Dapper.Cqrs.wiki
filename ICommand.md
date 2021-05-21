# ICommand implementations

Actual data modification SQL statements should be wrapped into ICommand interface implementation classes. This ensures immutability of given parameters for command and standard way on how to find all these SQL commands within application.

* [Properties](#properties)
* [Methods](#methods)
* [Samples](#entire-command-samples)
* [Base class](#baseclass)

These interface demands must be implemented:
### Properties

#### `string SqlStatement { get; }`
From `ICommandValidator` interface!

A string, containing actual SQL statement, which will be executed against database connection.

Examples:
```csharp
// Returning ID (two statements)
public string SqlStatement => @"
INSERT INTO Artist (
    Name
) VALUES (
    @Name
);
SELECT CAST(SCOPE_IDENTITY() as int)";
 
public string SqlStatement => @"
UPDATE Artist
   SET Name = @Name
 WHERE ArtistId = @ArtistId";

public string SqlStatement => @"
DELETE FROM Artist
      WHERE ArtistId = @id";
```

#### `object Parameters { get; }`
From `ICommandValidator` interface!

Prepares anonymous object for command, if it needs parameters. You can set it to null, if it is not required (rare with commands).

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
From `ICommand<T>` interface!

Actual method for asynchronous approach called when SQL needs to be executed and data returned. Usually contains only `session` method call, passing `SqlStatement` and `Parameters` parameters, but can be extended as any normal method to include much more preparation and data manipulation as part of it.

If not used - implementation can be omitted.

Samples:
```csharp
// Returns some int value (like inserted ID)
public async Task<int> ExecuteAsync(IDatabaseSession session)
    => await session.ExecuteAsync<int>(this.SqlStatement, this.Parameters);
```

#### `T Execute(IDatabaseSession session)`
From `ICommand<T>` interface!

Actual method for synchronous approach called when SQL needs to be executed and some data returned. Usually contains only `session` method call, passing `SqlStatement` and `Parameters` parameters, but can be extended as any normal method to include much more preparation and data manipulation as part of it.

If not used, implementation can be omitted.

Samples:
```csharp
// Returns some int (like inserted ID)
public int Execute(IDatabaseSession session)
    => session.Execute<int>(this.SqlStatement, this.Parameters);
```
#### `Task ExecuteAsync(IDatabaseSession session)`
From `ICommand` interface!

Actual method for asynchronous approach called when SQL needs to be executed without returning data. Usually contains only `session` method call, passing `SqlStatement` and `Parameters` parameters, but can be extended as any normal method to include much more preparation and data manipulation as part of it.

If not used - implementation can be omitted.

Samples:
```csharp
public async Task ExecuteAsync(IDatabaseSession session)
    => await session.ExecuteAsync(this.SqlStatement, this.Parameters);
```

#### `void Execute(IDatabaseSession session)`
From `ICommand` interface!

Actual method for synchronous approach called when SQL needs to be executed without data being returned. Usually contains only `session` method call, passing `SqlStatement` and `Parameters` parameters, but can be extended as any normal method to include much more preparation and data manipulation as part of it.

If not used, implementation can be omitted.

Samples:
```csharp
public void Execute(IDatabaseSession session)
    => session.Execute(this.SqlStatement, this.Parameters);
```

#### `void Validate(IDatabaseSession databaseSession)`
From `ICommandValidator` interface!

Method which can be called by some validation logic where you can write code to validate `SqlStatement`. In case if something being invalid:
```csharp
throw new DatabaseStatementSyntaxException(result, this.SqlStatement);
```
Leave empty if you do not require any validation.

## Entire Command samples
Here are given samples on several `ICommand` implementations from simplest to most complex.

```csharp
// Simplest, without ICommandValidator use
public sealed class UpdateArtistNameCommand : ICommand
{
    private const string _sql = "UPDATE Artist SET Name = @Name WHERE ArtistId = @Id";
    private object _parms;
    
    // Constructor, getting parameters
    public UpdateArtistName(int id, string name) {
        _parms = new { Id = id, Name = name };
    }
    
    // Execute methods
    public async Task ExecuteAsync(IDatabaseSession session)
            => await session.ExecuteAsync(_sql, _parms);
    public void Execute(IDatabaseSession session)
            => session.Execute(_sql, _parms);
}


// With ICommandValidator
public sealed class UpdateArtistNameCommand : ICommand, ICommandValidator
{
    // Making passed in parameters immutable
    private readonly int _id;
    private readonly string _name;
    
    public string SqlStatement = "UPDATE Artist SET Name = @Name WHERE ArtistId = @Id";
    public object Parameters = > new { Id = _id, Name = _name };
    
    // Constructor, getting parameters and storing in readonly fields
    public UpdateArtistName(int id, string name) {
        _id = id;
        _name = name;
    }
    
    // Execute methods
    public async Task ExecuteAsync(IDatabaseSession session)
            => await session.ExecuteAsync(this.SqlStatement, this.Parameters);
    public void Execute(IDatabaseSession session)
            => session.Execute(this.SqlStatement, this.Parameters);
    
    public void Validate(IDatabaseSession) { }
}


// Using some object and returning ID
public sealed class CreateAlbumCommand : ICommand<int>, ICommandValidator
{
    // Making passed in parameters immutable
    private readonly Album _dbObject;

    // Dapper does magic mapping _dbOject properties to @parameters in statement
    public string SqlStatement = @"
    INSERT INTO Album (Title, Year, ArtistId)
        VALUES (@Title, @Year, @ArtistId);
    SELECT CAST(SCOPE_IDENTITY() as int)";
    
    public object Parameters = > _dbObject;
    
    // Constructor, getting parameters and storing in readonly fields
    public CreateAlbumCommand(Album dbObject) {
        _dbObject = dbObject;
    }
    
    // Execute methods
    public async Task<int> ExecuteAsync(IDatabaseSession session)
        => await session.ExecuteAsync<int>(this.SqlStatement, this.Parameters);
    public int Execute(IDatabaseSession session)
        => session.Execute<int>(this.SqlStatement, this.Parameters);
}
```

## BaseClass
To avoid setting same things in `ICommand` implementations, you can create Base Class for actual classes to use and fill some things already, like empty `Validate()`, setting `Parameters` to null and predefine Execution methods as they are almost always the same.

```csharp
// Base class for non-returning data commands
public abstract class CommandBase
{
    public virtual string SqlStatement => "Should be overriden!";
    public virtual object Parameters => null;
    public virtual Task ExecuteAsync(IDatabaseSession session)
            => await session.ExecuteAsync(this.SqlStatement, this.Parameters);
    public virtual void Execute(IDatabaseSession session)
            => session.Execute(this.SqlStatement, this.Parameters);
    public void Validate(IDatabaseSession session) { }
}

// Your implementation becomes less boilerplate:
public sealed class UpdateArtistNameCommand : CommandBase, ICommand, ICommandValidator
{
    // Making passed in parameters immutable
    private readonly int _id;
    private readonly string _name;
    
    public override string SqlStatement = "UPDATE Artist SET Name = @Name WHERE ArtistId = @Id";
    public override object Parameters = > new { Id = _id, Name = _name };
    
    // Constructor, getting parameters and storing in readonly fields
    public UpdateArtistName(int id, string name) {
        _id = id;
        _name = name;
    }
    
    // Executes and Validate are in base class
}


// Base class for returning data commands
public abstract class CommandBase<T>
{
    public virtual string SqlStatement => "Should be overriden!";
    public virtual object Parameters => null;
    public virtual Task<T> ExecuteAsync(IDatabaseSession session)
            => await session.ExecuteAsync<T>(this.SqlStatement, this.Parameters);
    public virtual T Execute(IDatabaseSession session)
            => session.Execute<T>(this.SqlStatement, this.Parameters);
    public void Validate(IDatabaseSession session) { }
}

// Less boilerplate there, too
public sealed class CreateAlbumCommand : CommandBase<int>, ICommand<int>, ICommandValidator
{
    private readonly Album _dbObject;

    public override string SqlStatement = @"
    INSERT INTO Album (Title, Year, ArtistId)
        VALUES (@Title, @Year, @ArtistId);
    SELECT CAST(SCOPE_IDENTITY() as int)";
    
    public override object Parameters = > _dbObject;
    
    public CreateAlbumCommand(Album dbObject) => _dbObject = dbObject;

    // Again - Executes and Validate are in base class
}
```

### MsSqlCommandBase
For MS SQL Server there is such base class provided in Abstractions package - `MsSqlCommandBase`.
It provides all above shown above. As it implements also SQL statement validation method (it is not empty) - it contains much more required for that purpose. (See [Testing](Testing)). As testing also requires `SqlStatement` and `Parameters`, when using this base class - put `override` for this property when implement it in Query class.