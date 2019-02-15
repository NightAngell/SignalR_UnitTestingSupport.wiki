> ### All db providers (including mock by default) are internal lazy loaded, so don`t worry about performance.
## DbContextMock
```csharp
 //By default, pure TDbContext mock, without any setup.
 public Mock<TDbContext> DbContextMock;
```
## DbInMemorySqlite
```csharp
 //Relational database in memory. It provide pure instance without any data for every test and dispatch that instance after 
 //every test. During instance creation it ensure if db is created.
 //https://docs.microsoft.com/pl-pl/ef/core/miscellaneous/testing/sqlite
 public TDbContext DbInMemorySqlite;
```
## DbInMemory
```csharp
 //Database in memory (not really relational). It provide pure instance without any data for every test and dispatch that 
 //instance after every test. During instance creation it ensure if db is created.
 //https://docs.microsoft.com/pl-pl/ef/core/miscellaneous/testing/in-memory
 public TDbContext DbInMemory;
```