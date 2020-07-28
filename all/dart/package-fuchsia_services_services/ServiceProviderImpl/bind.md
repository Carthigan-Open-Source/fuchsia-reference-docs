
# bind method



void bind
([InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) interfaceRequest)


<p>Binds this object to the <code>interfaceRequest</code>.</p>

## Implementation

```dart
void bind(InterfaceRequest&lt;fidl.ServiceProvider&gt; interfaceRequest) {
  _binding.bind(this, interfaceRequest);
}
```


