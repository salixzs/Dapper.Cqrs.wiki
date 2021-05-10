# Testing ICommand SQL statement syntax

* Create new XUnit test project in visual studio.
* Add reference to `Salix.Dapper.Cqrs.MsSql.Testing.XUnit` package.
* Add reference to project, containing `ICommand` implementations.
* Make sure [special function exists in SQL Server database](Testing)

As we need actual database with structure matching application needs - tests are considered "assembly" or "integration" tests due to requirement of external IO component (database). 

`Dapper.Cqrs.Testing` package contains [XUnit test Fixture](https://xunit.net/docs/shared-context#class-fixture), which is capable of creating database connection and reusing it for all these tests ([Collection Fixture](https://xunit.net/docs/shared-context#class-fixture)). Due to some limitations in XUnit engine, there are still some things you should take care of in your test project:

### Creating Collection Definition
Collection definition is very simple empty class with `[CollectionDefinition]` attribute, which then should be put on all tests, which are to be part of database tests collection.
Here is sample of such collection definition class:

```csharp
using Salix.Dapper.Cqrs.MsSql.Testing.XUnit;

// <summary>
/// Collection attribute for Database tests, which requires the same (single) setup and dispose/cleanup.
/// This attribute should be put on all tests classes which require actual database to work with.
/// (Or on base class for all such tests).
/// </summary>
[CollectionDefinition(nameof(SqlTestsCollectionAttr))]
public class SqlTestsCollectionAttr : ICollectionFixture<SqlDatabaseFixture>
{
    // This class has no code, and is never created. Its purpose is simply
    // to be the placed on tests/test class to apply [CollectionDefinition]
}  

```
Here `SqlDatabaseFixture` is implemented fixture in `Dapper.Cqrs.Testing` package.You can choose other name of this collection class - it doesn't matter. Most important is the *name* of collection in `[CollectionDefinition(name)]` attribute. You must use exactly the same name on `[Collection]` attribute on test class. Thus - best to use `nameof` directive on collection class as shown in example.

### Creating base class for test classes
And in turn - it should be based on another base class `MsSqlTestBase` in `Dapper.Cqrs.Testing` package. Your base class can be decorated with `[Collection]` attribute to avoid doing it for all actual testing classes.
Also this base class should implement `GetSqlConnectionString()` method with something returning actual SQL Database connection string for tests to use.
Here is example:

```csharp
using Salix.Dapper.Cqrs.MsSql.Testing.XUnit;
using Xunit;

[Collection(nameof(SqlTestsCollectionAttr))]
public abstract class DatabaseTestsBase : MsSqlTestBase
{
    protected override string GetSqlConnectionString()
    {
        // Should get it from some configuration!
        return "Data Source=localhost;Initial Catalog=Chinook;Integrated Security=True;";
    }
}
```

### Fake object factory
As Commands are all about object saving into database, integration tests require more-or-less actual objects to perform such task. There is an interface in `Dapper.Cqrs.Testing` package, called `ITestObjectFactory` to be implemented in your testing project.

In Sample project and in general suggestion would be to use some random generated Database object factory helper - [Bogus](https://github.com/bchavez/Bogus) is best suited for this task. Here is factory implementation for Bogus, capable of supplying close-to-reality DB objects for integration tests:

```csharp
using Salix.Dapper.Cqrs.MsSql.Testing.XUnit;
using MyApp.Domain;

namespace Sample.AspNet5Api.Database.Tests.Faker
{
    public sealed class TestObjectFactory : ITestObjectFactory
    {
        /// <summary>
        /// Dictionary with DB Class names and method to execute which creates appropriate object.
        /// </summary>
        private readonly Dictionary<string, Func<object>> _instantiators = new();

        /// <summary>
        /// Explicit static constructor to tell C# compiler not to mark type as beforefieldinit.
        /// </summary>
        static TestObjectFactory() {}

        /// <summary>
        /// Prevents a default instance of the <see cref="TestObjectFactory"/> class from being created.
        /// </summary>
        private TestObjectFactory()
        {
            // Add all DDD database objects here with their Faker implementations.
            // Key = exact type full name of DB POCO Class;  Value = Function which needs to be called when is asked for this object fake
            _instantiators.Add(typeof(Artist).FullName, ArtistBogus.GetFake);
            _instantiators.Add(typeof(Album).FullName, AlbumBogus.GetFake);
        }
        
        public static TestObjectFactory Instance { get; } = new();

        /// <summary>
        /// Determines whether Factory has fake generator for the specified type (full name).
        /// </summary>
        public bool HasFakeFor(string fullName) => _instantiators.ContainsKey(fullName);

        /// <summary>
        /// Returns a test object (filled with dummy, but "real" data) for testing purposes.
        /// </summary>
        public T GetTestObject<T>() where T : class
        {
            string classFullName = typeof(T).FullName;
            if (!this.HasFakeFor(classFullName))
                throw new ArgumentException($"There is no defined instantiation for {classFullName} object.");
            return (T)_instantiators[classFullName]();
        }

        /// <summary>
        /// Returns a test object (filled with dummy, but "real" data) for testing purposes.
        /// </summary>
        public object GetTestObject(Type objectType)
        {
            string classFullName = objectType.FullName;
            if (!this.HasFakeFor(classFullName))
                throw new ArgumentException($"There is no defined instantiation for {classFullName} object.");
            return _instantiators[classFullName]();
        }
    }
}
```

This Factory is then to be passed into instance of dummy parameters helper method `HelperQueryCommandClasses.CreateDummyParametersForType(commandClassType, TestObjectFactory.Instance);
` so it can use these fake objects when generating dummy parameters in tests (see below).

For fake objects generation itself as mentioned - Bogus Faker is used, and here is simplistic class to generate Chinook DB Artist object:
```csharp
public static class ArtistBogus
{
    public static Faker<Artist> GetBogus() =>
        new Faker<Artist>()
            .RuleFor(p => p.ArtistId, f => f.Random.Int(min: 1))
            .RuleFor(p => p.Name, f => f.Person.FullName)
    ;

    public static Artist GetFake() => GetBogus().Generate();
}
```

### Actual ICommand test class
All above then gets together in actual test class.

```csharp
using System;
using Salix.Dapper.Cqrs.Abstractions;
using Salix.Dapper.Cqrs.MsSql.Testing.XUnit;
using MyApp.Commands;
using Xunit;
using Xunit.Abstractions;

namespace Sample.AspNet5Api.Database.Tests
{
    /// <summary>
    /// Test validates all existing ICommand implementations against database.
    /// </summary>
    public class CommandStatementValidationTests : DatabaseTestsBase
    {
        /// <summary>
        /// Constructor.
        /// </summary>
        public CommandStatementValidationTests(ITestOutputHelper outputHelper, SqlDatabaseFixture testFixture) =>
            this.InitializeTestContext(outputHelper, testFixture);

        /// <summary>
        /// MEGA-TEST, which looks up all ICommand implementations (see <see cref="HelperQueryCommandClasses.CommandValidatorClassesForAssemblyType"/> method in helper)
        /// It validates SqlStatement inside ICommand class by calling its Validate method.
        /// </summary>
        /// <param name="commandClassType">Type of the command class (supplied by [MemberData] attribute method).</param>
        /// <remarks>
        /// [MemberData] attribute parameters are:
        /// 1 - method to get all types of ICommandValidator classes,
        /// 2 - any existing ICommandValidator class from assembly where all those classes are located,
        /// 3 - Class (static), where Method (1) is to be found.
        /// </remarks>
        [Theory(DisplayName = "Command validate for: ")]
        [MemberData(nameof(HelperQueryCommandClasses.CommandValidatorClassesForAssemblyType), typeof(ArtistCreateCommand), MemberType = typeof(HelperQueryCommandClasses))]
        public void CommandClass_SqlValidate_Succeeds(Type commandClassType)
        {
            // We need as-if-real parameters supplied for query (if any)
            object[] parameters = HelperQueryCommandClasses.CreateDummyParametersForType(commandClassType, TestObjectFactory.Instance);
            var instance = (ICommandValidator)Activator.CreateInstance(commandClassType, parameters);
            instance.Validate(this.TestFixture.SqlSession);

            // Make sure UPDATE and DELETE statements are containing WHERE clause to avoid all-update or all-delete situations.
            if ((instance.SqlStatement.StartsWith(
                     "UPDATE",
                     StringComparison.InvariantCultureIgnoreCase)
                 || instance.SqlStatement.StartsWith("DELETE", StringComparison.InvariantCultureIgnoreCase))
                && !instance.SqlStatement.Contains("WHERE", StringComparison.InvariantCultureIgnoreCase))
            {
                throw new DatabaseStatementSyntaxException("UPDATE or DELETE statement without WHERE clause.", instance.SqlStatement);
            }
        }
    }
}
```

If all is done as shown above (see also [Sample solution](AspNet5ApiSample) for actual code), then executing this one single test will find all existing `ICommandValidator` implementation classes and runs a test on them.

See also:Izņemt pakas [IQueries Syntax tests](QueryTesting)