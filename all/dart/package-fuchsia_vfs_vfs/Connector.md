
# Connector&lt;T> typedef



void Connector
([InterfaceRequest](../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> request)

<p>Function passed by service implementation which can be
used to serve connection over <code>request</code>.</p>

## Implementation

```dart
typedef Connector&lt;T&gt; = void Function(fidl.InterfaceRequest&lt;T&gt; request);
```

