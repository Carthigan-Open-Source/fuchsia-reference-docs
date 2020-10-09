
# ChildView constructor




ChildView({[ChildViewConnection](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection-class.md) connection, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) hitTestable: true, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable: true})

<p>Creates a widget that is replaced by content from another process.</p>

## Implementation

```dart
ChildView({this.connection, this.hitTestable = true, this.focusable = true})
    : super(key: GlobalObjectKey(connection));
```


