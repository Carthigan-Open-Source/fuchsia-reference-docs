
# bind method

    *<Null safety>*


void bind
(dynamic interfaceRequest)


<p>Binds this object to the <code>interfaceRequest</code>.</p>

## Implementation

```dart
void bind(InterfaceRequest<fidl.ServiceProvider> interfaceRequest) {
  _binding.bind(this, interfaceRequest);
}
```


