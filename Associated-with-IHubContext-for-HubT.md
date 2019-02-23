# How use it?
1. In your test create instance of ```UnitTestingSupportForIHubContext<THub, TIHubResponses>```.
2. Inject ```UnitTestingSupportForIHubContext.IHubContextMock.Object``` where you want (for example, service).
3. Call tested method.
4. Verify (example below).
# Example
```csharp
 public void TestedMethodName_TestScenario_ExpectedResult()
 {
   //Arrange
   var iHubContextSupport = new UnitTestingSupportForIHubContext<ExampleGenericHub>();
   var exampleService = new ServiceWhichUseIHubContext(iHubContextSupport.IHubContextMock.Object);
   
   //Act
   //Assume NotifyAllAboutSomething call inside:
   //Clients
   //  .All
   //     .NotifyAboutSomethingAwesome("First argument", "SecondArgument");
   service.NotifyAllAboutSomething();

   //Assert
   //Here we must use SendCoreAsync instead of SendAsync, 
   //because SendAsync is static method (extension method)
   //This is no big problem see SendAsync vs SendCoreAsync link below.
   iHubContextSupport.ClientsAllMock
       .Verify(
           x => x.NotifyAboutSomethingAwesome("First argument" ,  "SecondArgument"),
           Times.Once()
       );
 }
```