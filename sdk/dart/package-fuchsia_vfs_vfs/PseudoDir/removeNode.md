
# removeNode method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) removeNode
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)


<p>Removes a directory entry with the given <code>name</code>.</p>
<p>Returns <code>ZX.OK</code> on success.
Returns <code>ZX.RR_NOT_FOUND</code> if there is no node with the given name.</p>

## Implementation

```dart
int removeNode(String name) {
  var e = _entries.remove(name);
  if (e == null) {
    return ZX.ERR_NOT_FOUND;
  }
  _treeEntries.remove(e);
  return ZX.OK;
}
```


