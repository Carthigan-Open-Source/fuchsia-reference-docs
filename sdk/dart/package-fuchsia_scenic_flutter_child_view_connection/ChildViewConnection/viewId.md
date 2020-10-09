
# viewId property



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) viewId
  


<p>Gets the view id from <a href="../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnection/viewHolderToken.md">viewHolderToken</a>.</p>

## Implementation

```dart
int get viewId => viewHolderToken.value.handle.handle;
```


