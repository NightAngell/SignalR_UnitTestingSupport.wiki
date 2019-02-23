TODO add list of available mocks

# How use it?
1. In your test create instance of ```UnitTestingSupportForIHubContext<TNonGenericHub> where TNonGenericHub : Hub```.
2. Inject ```UnitTestingSupportForIHubContext.IHubContextMock.Object``` where you want (for example, service).
3. Call tested method.
4. Verify (example below).
# Example
```csharp
 public void TestedMethodName_TestScenario_ExpectedResult()
 {
   //Arrange
   var iHubContextSupport = new UnitTestingSupportForIHubContext<ExampleNonGenericHub>();
   var exampleService = new ServiceWhichUseIHubContext(unitTestingSupport.IHubContextMock.Object);
   
   //Act
   //Assume NotifyAllAboutSomething call inside:
   //Clients
   //  .All
   //     .SendAsync("NotifyAboutSomethingAwesome", "First argument", "SecondArgument");
   service.NotifyAllAboutSomething();

   //Assert
   //Here we must use SendCoreAsync instead of SendAsync, 
   //because SendAsync is static method (extension method)
   //This is no big problem see SendAsync vs SendCoreAsync link below.
   iHubContextSupport.ClientsAllMock
       .Verify(
           x => x.SendCoreAsync(
              "NotifyAboutSomethingAwesome", 
              new object[] {"First argument" ,  "SecondArgument"}, 
              It.IsAny<CancellationToken>())
       );
 }
```
## [SendAsync vs SendCoreAsync](https://github.com/NightAngell/SignalR_UnitTestingSupport/wiki/Associated-with-testing-Hub#sendasync-vs-sendcoreasync)