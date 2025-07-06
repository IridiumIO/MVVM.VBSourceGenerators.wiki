Fields decorated with this will have a `Broadcast(oldValue, newValue, "PropertyName")` call added to the generated property. 

```py

<ObservableProperty>
<NotifyPropertyChangedRecipients>
private _FirstName As String

```

### Supported on

- [x] Fields
- [ ] Properties (VB.NET does not support partial properties)
- [ ] Classes