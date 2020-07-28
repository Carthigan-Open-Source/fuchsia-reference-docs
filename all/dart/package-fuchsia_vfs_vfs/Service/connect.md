
# connect method


- @override

[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) connect
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])
_override_

<p>Connect to this vnode.
All flags and modes are defined in
<a href="https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io/io.fidl">https://fuchsia.googlesource.com/fuchsia/+/master/zircon/system/fidl/fuchsia-io/io.fidl</a></p>
<p>By default param <code>#parentFlags</code> is all rights, so that open will allow
all rights requested on the incoming <code>request</code>.
This param is used by clone to restrict cloning.</p>

## Implementation

```dart
@override
int connect(int flags, int mode, fidl.InterfaceRequest&lt;Node&gt; request,
    [int parentFlags = Flags.fsRights]) {
  if (_closed) {
    sendErrorEvent(flags, ZX.ERR_NOT_SUPPORTED, request);
    return ZX.ERR_NOT_SUPPORTED;
  }
  var status = _validateFlagsAndMode(flags, mode);
  if (status != ZX.OK) {
    sendErrorEvent(flags, status, request);
    return status;
  }
  _connector(fidl.InterfaceRequest(request.passChannel()));

  return ZX.OK;
}
```


