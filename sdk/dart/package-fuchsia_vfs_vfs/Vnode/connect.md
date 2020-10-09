
# connect method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) connect
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])


<p>Connect to this vnode.
All flags and modes are defined in
<a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io/io.fidl">https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io/io.fidl</a></p>
<p>By default param <code>#parentFlags</code> is all rights, so that open will allow
all rights requested on the incoming <code>request</code>.
This param is used by clone to restrict cloning.</p>

## Implementation

```dart
int connect(int flags, int mode, InterfaceRequest<Node> request,
    [int parentFlags = Flags.fsRights]);
```


