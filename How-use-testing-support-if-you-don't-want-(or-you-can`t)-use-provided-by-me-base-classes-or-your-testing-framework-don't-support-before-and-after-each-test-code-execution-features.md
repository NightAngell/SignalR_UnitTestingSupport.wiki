> All support for hubs testing is in ```SignalR_UnitTestingSupportCommon.Hubs``` namespace

> All support for testing with IHubContext is in ```SignalR_UnitTestingSupportCommon.IHubContextSupport``` namespace

## Installation
1. Download AspNetCore.SignalR.UnitTestingSupport.Common nuget: https://www.nuget.org/packages/AspNetCore.SignalR.UnitTestingSupport.Common/
> At this point support for IHubContext is implemented, cause it`s fully implemented in this nuget. If you need just IHubContextSupport (without support for hubs testing) read this:  [IHubContext for Hub](https://github.com/NightAngell/SignalR_UnitTestingSupport/wiki/Associated-with-IHubContext-for-Hub) or [IHubContext for HubT](https://github.com/NightAngell/SignalR_UnitTestingSupport/wiki/Associated-with-IHubContext-for-HubT).

## How to use (example below)
### 1) Initialization
### For testing ```Hub```
Instead inheriting from ```HubUnitTestsBase```, create instance ```HubUnitTestsSupport```.
### For testing ```Hub<T>```
Instead inheriting from ```HubUnitTestsBase<T>```, create instance ```HubUnitTestsSupport<T>```.
### For testing ```Hub``` with ```Entity Framework Core```
Instead inheriting from ```HubUnitTestsWithEF<TDbContext>```, create instance ```HubUnitTestsWithEFSupport<TDbContext>```.
### For testing ```Hub<T>``` with ```Entity Framework Core```
Instead inheriting from ```HubUnitTestsWithEF<T, TDbContext>```, create instance ```HubUnitTestsWithEFSupport<T, TDbContext>```.
### 2) Setup before test and clear after test
After initialization support class call ```SetUp``` method on it`s instance.                                      
For testing with EF: Remember to call ```TearDown``` on support class instance after test.
### 3) Call tested method
### 4) Verify (Example below)
## Unit testing support base classes vs direct initialization example
### Same test with initialization approach 
```csharp
  public void TestedMethodName_TestScenario_ExpectedResult()
  {
     var support = new HubUnitTestsSupport();
     support.SetUp();
     var exampleHub = new ExampleHub();
     support.AssignToHubRequiredProperties(exampleHub);
     
     //Assume DoSomething call inside:
     //Clients
     //  .Caller
     //     .SendAsync("NotifyAboutSomethingAwesome", "First argument", "SecondArgument");
     exampleHub.DoSomething();

     support
       .ClientsCallerMock
       .Verify(
          x => x.SendCoreAsync(
             "NotifyAboutSomethingAwesome", 
             new object[] {"First argument" ,  "SecondArgument"}, 
             It.IsAny<CancellationToken>())
       );
  }
```
### Same test with base class inheritance approach 
```csharp
  public void TestedMethodName_TestScenario_ExpectedResult()
  {
     var exampleHub = new ExampleHub();
     AssignToHubRequiredProperties(exampleHub);
     
     //Assume DoSomething call inside:
     //Clients
     //  .Caller
     //     .SendAsync("NotifyAboutSomethingAwesome", "First argument", "SecondArgument");
     exampleHub.DoSomething();

     ClientsCallerMock
       .Verify(
          x => x.SendCoreAsync(
             "NotifyAboutSomethingAwesome", 
             new object[] {"First argument" ,  "SecondArgument"}, 
             It.IsAny<CancellationToken>())
       );
  }
```
As you can see this approaches are really similar. All differences:
```csharp
   var support = new HubUnitTestsSupport();
   support.SetUp();
   ...
   support.AssignToHubRequiredProperties(exampleHub);
   ...
   support
      .ClientsCallerMock
```
Then you can use same docs as for base classes.
## [SendAsync vs SendCoreAsync](https://github.com/NightAngell/SignalR_UnitTestingSupport/wiki/Associated-with-testing-Hub#sendasync-vs-sendcoreasync)