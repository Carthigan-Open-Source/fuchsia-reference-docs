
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
void open(
    int flags, int mode, String path, fidl.InterfaceRequest<Node> request,
    [int parentFlags = Flags.fsRights]) {
  if (path.startsWith('/') || path == '') {
    sendErrorEvent(flags, ZX.ERR_BAD_PATH, request);
    return;
  }
  var p = path;
  // remove all ./, .//, etc
  while (p.startsWith('./')) {
    var index = 2;
    while (index < p.length && p[index] == '/') {
      index++;
    }
    p = p.substring(index);
  }

  if (p == '.' || p == '') {
    connect(flags, mode, request, parentFlags);
    return;
  }
  var index = p.indexOf('/');
  var key = '';
  if (index == -1) {
    key = p;
  } else {
    key = p.substring(0, index);
  }
  if (!_isLegalObjectName(key)) {
    sendErrorEvent(flags, ZX.ERR_BAD_PATH, request);
  } else if (_entries.containsKey(key)) {
    var e = _entries[key];
    // final element, open it
    if (index == -1) {
      e.node.connect(flags, mode, request, parentFlags);
      return;
    } else if (index == p.length - 1) {
      // '/' is at end, should be a directory, add flag
      e.node.connect(flags | openFlagDirectory, mode, request, parentFlags);
      return;
    } else {
      // forward request to child Vnode and let it handle rest of path.
      return e.node
          .open(flags, mode, p.substring(index + 1), request, parentFlags);
    }
  } else {
    sendErrorEvent(flags, ZX.ERR_NOT_FOUND, request);
  }
}
```


