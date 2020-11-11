
# Connector&lt;T> typedef

    *<Null safety>*


void Connector
(dynamic request)

<p>Function passed by service implementation which can be
used to serve connection over <code>request</code>.</p>

## Implementation

```dart
typedef Connector<T> = void Function(fidl.InterfaceRequest<T> request);
```

