


# connect method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

int connect
(dynamic flags, int mode, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [dynamic parentFlags])

_override_



<p>Connects to this instance of <a href="../../package-fuchsia_vfs_vfs/PseudoDir-class.md">PseudoDir</a> and serves
<code>fidl_fuchsia_io.Directory</code> over fidl.</p>



## Implementation

```dart
@override
int connect(OpenFlags flags, int mode, fidl.InterfaceRequest<Node> request,
    [OpenFlags? parentFlags]) {
  if (_isClosed) {
    sendErrorEvent(flags, ZX.ERR_NOT_SUPPORTED, request);
    return ZX.ERR_NOT_SUPPORTED;
  }
  // There should be no modeType* flags set, except for, possibly,
  // modeTypeDirectory when the target is a pseudo dir.
  if ((mode & ~modeProtectionMask) & ~modeTypeDirectory != 0) {
    sendErrorEvent(flags, ZX.ERR_INVALID_ARGS, request);
    return ZX.ERR_INVALID_ARGS;
  }

  var connectFlags = filterForNodeReference(flags);

  // Explicitly expand openFlagPosixDeprecated into new equivalent flags.
  // TODO(fxbug.dev/81185): Remove entire branch when flag is removed from fuchsia.io.
  if ((connectFlags & openFlagPosixDeprecated) != OpenFlags.$none) {
    connectFlags |= openFlagPosixWritable | openFlagPosixExecutable;
    connectFlags &= ~openFlagPosixDeprecated;
  }

  parentFlags ??= Flags.fsRightsDefault();
  // Grant POSIX clients additional rights.
  if (Flags.isPosixWritable(connectFlags)) {
    connectFlags |= parentFlags & openRightWritable;
  }
  if (Flags.isPosixExecutable(connectFlags)) {
    connectFlags |= parentFlags & openRightExecutable;
  }
  // Clear any remaining POSIX right expansion flags.
  connectFlags &= ~(openFlagPosixWritable | openFlagPosixExecutable);

  final status = _validateFlags(connectFlags);
  if (status != ZX.OK) {
    sendErrorEvent(connectFlags, status, request);
    return status;
  }
  final connection = _DirConnection(
      mode, connectFlags, this, fidl.InterfaceRequest(request.passChannel()));
  _connections.add(connection);
  return ZX.OK;
}
```







