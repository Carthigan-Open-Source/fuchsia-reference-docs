
# connect method


- @override

[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) connect
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])
_override_

<p>Connects to this instance of <a href="../../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> and serves
<code>fushsia.io.Directory</code> over fidl.</p>

## Implementation

```dart
@override
int connect(int flags, int mode, fidl.InterfaceRequest&lt;Node&gt; request,
    [int parentFlags = Flags.fsRights]) {
  if (_isClosed) {
    sendErrorEvent(flags, ZX.ERR_NOT_SUPPORTED, request);
    return ZX.ERR_NOT_SUPPORTED;
  }
  &#47;&#47; There should be no modeType* flags set, except for, possibly,
  &#47;&#47; modeTypeDirectory when the target is a pseudo dir.
  if ((mode &amp; ~modeProtectionMask) &amp; ~modeTypeDirectory != 0) {
    sendErrorEvent(flags, ZX.ERR_INVALID_ARGS, request);
    return ZX.ERR_INVALID_ARGS;
  }

  var connectFlags = filterForNodeReference(flags);

  if (Flags.isPosix(connectFlags)) {
    &#47;&#47; grant POSIX clients additional rights
    var parentRights = parentFlags &amp; Flags.fsRights;
    connectFlags |= parentRights;
    connectFlags &amp;= ~openFlagPosix;
    &#47;&#47; Mounting is not supported
    connectFlags &amp;= ~openRightAdmin;
  }

  var status = _validateFlags(connectFlags);
  if (status != ZX.OK) {
    sendErrorEvent(connectFlags, status, request);
    return status;
  }
  var connection = _DirConnection(
      mode, connectFlags, this, fidl.InterfaceRequest(request.passChannel()));
  _connections.add(connection);
  return ZX.OK;
}
```


