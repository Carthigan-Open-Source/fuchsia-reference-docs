
# open method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void open
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])
_override_

<p>This function is called from <code>fuchsia.io.Directory#open</code>.
This function parses path and opens correct node.</p>
<p>Vnode provides a simplified implementation for non-directory types.
Behavior:
For directory types, it will throw UnimplementedError error.
For non empty path it will fail with <code>ERR_NOT_DIR</code>.</p>

## Implementation

```dart
@override
void open(int flags, int mode, String path,
    fidl.InterfaceRequest<fidl_io.Node> request,
    [int parentFlags = Flags.fsRights]) {
  if (_inheritedNodes.contains(path)) {
    _directory.open(flags, mode, path, request);
  } else {
    super.open(flags, mode, path, request, parentFlags);
  }
}
```


