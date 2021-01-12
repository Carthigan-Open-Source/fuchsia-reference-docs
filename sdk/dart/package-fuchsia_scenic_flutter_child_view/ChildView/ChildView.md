
# ChildView constructor

    *<Null safety>*



ChildView({required [ChildViewConnection](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection-class.md) connection, bool hitTestable: true, bool focusable: true})

<p>Creates a widget that is replaced by content from another process.</p>

## Implementation

```dart
ChildView(
    {required this.connection,
    this.hitTestable = true,
    this.focusable = true})
    : super(key: GlobalObjectKey(connection));
```


