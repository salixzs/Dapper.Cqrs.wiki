# Logging

Package utilizes extensive logging of its internal work to be able to pinpoint problems during application debugging.

Logging statements are emitted when Logging level is set to either **Debug** or **Trace**.

*Imagine business operation doing two queries onto database.*

When **Debug** level is used, business operation emits these log statements:
```text
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: Connection to Chinook opened in 3,334 ms (Hash: 12547953).
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: SQL statement executed in 3,13 ms.
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: SQL statement executed in 1,839 ms.
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: Connection closed (ReleaseConnection). (Hash: 12547953)
```

When logging level is set to **Trace** (extensive logging), these statements are getting into log:
```text
Salix.Dapper.Cqrs.MsSql.SqlDatabaseSession: Trace: QueryFirstOrDefaultAsync<T>(SELECT ArtistId, Name FROM Artist WHERE ArtistId = @id) called with expected return of type Artist.
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Created new MS SQL connection with Hash: 12547953 to DBSERVER:Chinook
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Opening SQL connection (Hash: 12547953).
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Event: MS SQL Connection StateChange (Closed => Open)
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: Connection to Chinook opened in 3,334 ms (Hash: 12547953).
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Created new SQL transaction with Hash: 11429296 with Isolation level ReadCommitted onto connection 12547953.
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Attempting to execute SQL statement (ExecuteSql).
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: SQL statement executed in 3,13 ms.
Salix.Dapper.Cqrs.MsSql.SqlDatabaseSession: Trace: QueryAsync<T>(SELECT AlbumId, Arti… FROM Album WHERE ArtistId = @id) called with expected return of type IEnumerable<Album>.
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Attempting to execute SQL statement (ExecuteSql).
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: SQL statement executed in 1,839 ms.
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: SQL Transaction (Hash: 11429296) Commit in ReleaseConnection (business operation complete).
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Event: MS SQL Connection StateChange (Open => Closed)
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Debug: Connection closed (ReleaseConnection). (Hash: 12547953)
Salix.Dapper.Cqrs.MsSql.DatabaseContext: Trace: Event: MS SQL Connection got disposed
```

When lowest level - Trace is set, you can see whether database connection and transaction is the same for all database queries - see Hash value - it should stay the same for same object types.