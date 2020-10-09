
# connect method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) connect
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) mode, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])
_override_

<p>Connects to this instance of <a href="../../package-fuchsia_vfs_vfs/PseudoFile-class.md">PseudoFile</a> and serves <code>fushsia.io.File</code> over fidl.</p>

## Implementation

```dart
@override
int connect(int flags, int mode, fidl.InterfaceRequest<Node> request,
    [int parentFlags = Flags.fsRights]) {
  if (_isClosed) {
    sendErrorEvent(flags, ZX.ERR_NOT_SUPPORTED, request);
    return ZX.ERR_NOT_SUPPORTED;
  }
  // There should be no MODE_TYPE_* flags set, except for, possibly,
  // MODE_TYPE_FILE when the target is a pseudo file.
  if ((mode & ~modeProtectionMask) & ~modeTypeFile != 0) {
    sendErrorEvent(flags, ZX.ERR_INVALID_ARGS, request);
    return ZX.ERR_INVALID_ARGS;
  }

  var connectFlags = filterForNodeReference(flags);
  var status = _validateFlags(parentFlags, connectFlags);
  if (status != ZX.OK) {
    sendErrorEvent(connectFlags, status, request);
    return status;
  }

  var connection = _FileConnection(
      capacity: _capacity,
      flags: connectFlags,
      file: this,
      mode: mode,
      request: fidl.InterfaceRequest<File>(request.passChannel()));

  // [connection] will also send on_open success event.
  _connections.add(connection);
  return ZX.OK;
}
```


