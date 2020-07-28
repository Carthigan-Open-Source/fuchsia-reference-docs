
# open method


- @override

void open
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) mode, [String](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/String-class.html) path, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request, [[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) parentFlags = Flags.fsRights])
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
    int flags, int mode, String path, fidl.InterfaceRequest&lt;Node&gt; request,
    [int parentFlags = Flags.fsRights]) {
  if (path.startsWith(&#39;&#47;&#39;) || path == &#39;&#39;) {
    sendErrorEvent(flags, ZX.ERR_BAD_PATH, request);
    return;
  }
  var p = path;
  &#47;&#47; remove all .&#47;, .&#47;&#47;, etc
  while (p.startsWith(&#39;.&#47;&#39;)) {
    var index = 2;
    while (index &lt; p.length &amp;&amp; p[index] == &#39;&#47;&#39;) {
      index++;
    }
    p = p.substring(index);
  }

  if (p == &#39;.&#39; || p == &#39;&#39;) {
    connect(flags, mode, request, parentFlags);
    return;
  }
  var index = p.indexOf(&#39;&#47;&#39;);
  var key = &#39;&#39;;
  if (index == -1) {
    key = p;
  } else {
    key = p.substring(0, index);
  }
  if (!_isLegalObjectName(key)) {
    sendErrorEvent(flags, ZX.ERR_BAD_PATH, request);
  } else if (_entries.containsKey(key)) {
    var e = _entries[key];
    &#47;&#47; final element, open it
    if (index == -1) {
      e.node.connect(flags, mode, request, parentFlags);
      return;
    } else if (index == p.length - 1) {
      &#47;&#47; &#39;&#47;&#39; is at end, should be a directory, add flag
      e.node.connect(flags | openFlagDirectory, mode, request, parentFlags);
      return;
    } else {
      &#47;&#47; forward request to child Vnode and let it handle rest of path.
      return e.node
          .open(flags, mode, p.substring(index + 1), request, parentFlags);
    }
  } else {
    sendErrorEvent(flags, ZX.ERR_NOT_FOUND, request);
  }
}
```


