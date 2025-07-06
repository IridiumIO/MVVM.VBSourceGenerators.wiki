Fields decorated with this will have a `Broadcast` call added to the generated property. 

[Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/communitytoolkit/mvvm/generators/observableproperty#sending-notification-messages)

```py

<ObservableProperty>
<NotifyPropertyChangedRecipients>
private _FirstName As String

```

### Supported on

- [x] Fields
- [ ] Properties (VB.NET does not support partial properties)
- [ ] Classes

### Requires
- Class must be partial
- Class must inherit from `ObservableRecipient`
- Class-level <ObservableRecipient> attribute is not supported yet