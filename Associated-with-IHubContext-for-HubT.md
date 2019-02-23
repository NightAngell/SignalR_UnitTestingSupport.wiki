TODO add list of available mocks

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
   var iHubContextSupport 
           = new UnitTestingSupportForIHubContext<ExampleGenericHub, IGenericHubResponses>();
   var exampleService 
           = new ServiceWhichUseIHubContext(iHubContextSupport.IHubContextMock.Object);
   
   //Act
   //Assume NotifyAllAboutSomething call inside:
   //Clients
   //  .All
   //     .NotifyAboutSomethingAwesome("First argument", "SecondArgument");
   service.NotifyAllAboutSomething();

   //Assert
   iHubContextSupport.ClientsAllMock
       .Verify(
           x => x.NotifyAboutSomethingAwesome("First argument" ,  "SecondArgument"),
           Times.Once()
       );
 }
```