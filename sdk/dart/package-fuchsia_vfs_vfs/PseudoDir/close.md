
# close method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void close
()
_override_

<p>Close this node and all of its bindings and children.</p>

## Implementation

```dart
@override
void close() {
  _isClosed = true;
  for (var entry in _entries.entries) {
    entry.value.node.close();
  }
  removeAllNodes();
  // schedule a task because if user closes this as soon as
  // they open a connection, dart fidl binding throws exception due to
  // event(OnOpen) on this fidl.
  scheduleMicrotask(() {
    for (var c in _connections) {
      c.closeBinding();
    }
    _connections.clear();
  });
}
```


