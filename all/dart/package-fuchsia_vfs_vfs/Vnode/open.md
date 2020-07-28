
# open method



void open
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])


<p>This function is called from <code>fuchsia.io.Directory#open</code>.
This function parses path and opens correct node.</p>
<p>Vnode provides a simplified implementation for non-directory types.
Behavior:
For directory types, it will throw UnimplementedError error.
For non empty path it will fail with <code>ERR_NOT_DIR</code>.</p>

## Implementation

```dart
void open(int flags, int mode, String path, InterfaceRequest&lt;Node&gt; request,
    [int parentFlags = Flags.fsRights]) {
  if (type() == direntTypeDirectory) {
    &#47;&#47; dir types should implement this function
    throw UnimplementedError();
  }
  sendErrorEvent(flags, ZX.ERR_NOT_DIR, request);
}
```


