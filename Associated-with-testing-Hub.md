# List of preconfigured mocks.

```csharp
   public Mock<IHubCallerClients> ClientsMock { get; private set; }

   public Mock<IClientProxy> ClientsAllMock { get; private set; }
   public Mock<IClientProxy> ClientsAllExceptMock { get; private set; }
   public Mock<IClientProxy> ClientsCallerMock { get; private set; }
   public Mock<IClientProxy> ClientsClientMock { get; private set; }
   public Mock<IClientProxy> ClientsClientsMock { get; private set; }
   public Mock<IClientProxy> ClientsGroupMock { get; private set; }
   public Mock<IClientProxy> ClientsGroupExceptMock { get; private set; }
   public Mock<IClientProxy> ClientsGroupsMock { get; private set; }
   public Mock<IClientProxy> ClientsOthersMock { get; private set; }
   public Mock<IClientProxy> ClientsOthersInGroupMock { get; private set; }
   public Mock<IClientProxy> ClientsUserMock { get; private set; }
   public Mock<IClientProxy> ClientsUsersMock { get; private set; }
```
# How test Hub using this mocks?
//TODO