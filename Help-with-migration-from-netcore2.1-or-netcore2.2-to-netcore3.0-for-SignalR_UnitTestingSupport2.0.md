# This informations are dedicated to Entity Framework Core users. If you are not using EF Core, but something else (NHibernate for example), then you shouldn`t have any problems with migration.

>### Because Microsoft made some breaking changes in ASP.NET Core and now Entity Framework Core and related with Entity Framework core libs are no longer part of ASP.NET Core by default. You need add them to your project by yourself.

If you getting any errors after update to netcore3.0, for example:
System.TypeLoadException : Could not load type 'Microsoft.EntityFrameworkCore.Infrastructure.IDbContextOptionsExtensionWithDebugInfo' from assembly 'Microsoft.EntityFrameworkCore, Version=3.0.0.0, Culture=neutral, PublicKeyToken=adb9793829ddae60'.

just install following nugets to your test project:
- Microsoft.EntityFrameworkCore
- Microsoft.EntityFrameworkCore.InMemory
- Microsoft.EntityFrameworkCore.Sqlite

If problem was related to my lib, now should be resolved. But feel free to open new [issue](https://github.com/NightAngell/SignalR_UnitTestingSupport/issues).


***
Remember,to add `Microsoft.EntityFrameworkCore` to your main project (If you use EF Core). Also, you need to add `Microsoft.EntityFrameworkCore.Tools` to enable **migrations**. Also remember to add nuget related to your database provider for example for SqlServer: `Microsoft.EntityFrameworkCore.SqlServer`