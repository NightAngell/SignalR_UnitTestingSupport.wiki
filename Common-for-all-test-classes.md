## Assign required properties to hub (Important for all test clases)
> ```AssignToHubRequiredProperties``` is responsible for assign ```Context, Groups, Clients``` mocks to ```Hub (Hub<T>)```.

> Throws NullArgumentException if We pass null as parameter
```csharp
  //For Hub
  public void AssignToHubRequiredProperties(Hub hub);

  //For Hub<T>
  public void AssignToHubRequiredProperties(Hub<T> hub);
```
For example:
```csharp
 var exampleHub = new ExampleHub();
 AssignToHubRequiredProperties(exampleHub);
```

## ContextMock 
```csharp
//Mock for Microsoft.AspNetCore.SignalR.Hub.Context
public Mock<HubCallerContext> ContextMock { get; internal set; }
```
It have only two setups.
```csharp 
ContextMock.Setup(x => x.Items).Returns(ItemsFake);

//Conn id is guid. It is different in each test. But is same in scope of test.
ContextMock.Setup(x => x.ConnectionId).Returns(connId);
```

## ItemsFake
```csharp
 //Fake for Microsoft.AspNetCore.SignalR.Hub.Context.Items
 public Dictionary<object, object> ItemsFake { get; internal set; }
```
Example of use:
```csharp
ItemsFake.Add("key", "value");
...
if(!ItemsFake.ContainsKey("key"))
{
  throw new Exception("Context items not contain required key")
}

if(!ItemsFake.ContainsValue("value"))
{
  throw new Exception("Context items not contain required value")
}

//For Nunit: throw new AssertionException($"Context items don`t contain that key-value pair: {key}-{value}");
VerifyContextItemsContainKeyValuePair("key", "value");
```
### Usefull methods assoctiated with ItemsFake
```csharp
 //For NUnit: Throw AssertionException when context items not contain that key value pair
 public void VerifyContextItemsContainKeyValuePair(object key, object value)
```
## GroupsMock
```csharp
//Mock for Microsoft.AspNetCore.SignalR.Hub.Groups
public Mock<IGroupManager> GroupsMock { get; internal set; }
```
### Usefull methods assoctiated with GroupsMocs
> This all methods throw Moq.MockException if verify test is invalid
```csharp

 public void VerifySomebodyAddedToGroup(Times times);
 public void VerifySomebodyAddedToGroup(Times times, string groupName);
 public void VerifySomebodyAddedToGroup(Times times, string groupName, string connectionId);
 public void VerifyUserAddedToGroupByConnId(Times times, string connectionId);

 public void VerifySomebodyRemovedFromGroup(Times times);
 public void VerifySomebodyRemovedFromGroup(Times times, string groupName);
 public void VerifySomebodyRemovedFromGroup(Times times, string groupName, string connectionId);
 public void VerifyUserRemovedFromGroupByConnId(Times times, string connectionId);
```
Of course instead of this methods you can use GroupsMocks directly, for example:
```csharp
 //Instead use this
 public void VerifySomebodyRemovedFromGroup(Times times, string groupName, string connectionId)
 //Use this
 GroupsMock
   .Verify(x => x.RemoveFromGroupAsync(
       connectionId,
       groupName,
       It.IsAny<CancellationToken>()),
       times
 );
```
