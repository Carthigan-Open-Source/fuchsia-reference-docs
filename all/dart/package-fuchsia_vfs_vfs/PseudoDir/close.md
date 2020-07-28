
# close method


- @override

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
  &#47;&#47; schedule a task because if user closes this as soon as
  &#47;&#47; they open a connection, dart fidl binding throws exception due to
  &#47;&#47; event(OnOpen) on this fidl.
  scheduleMicrotask(() {
    for (var c in _connections) {
      c.closeBinding();
    }
    _connections.clear();
  });
}
```


