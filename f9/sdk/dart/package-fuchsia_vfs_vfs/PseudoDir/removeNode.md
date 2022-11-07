


# removeNode method




    *[<Null safety>](https://dart.dev/null-safety)*




int removeNode
(String name)





<p>Removes a directory entry with the given <code>name</code>.</p>
<p>Returns <code>ZX.OK</code> on success.
Returns <code>ZX.RR_NOT_FOUND</code> if there is no node with the given name.</p>



## Implementation

```dart
int removeNode(String name) {
  final e = _entries.remove(name);
  if (e == null) {
    return ZX.ERR_NOT_FOUND;
  }
  _treeEntries.remove(e);
  return ZX.OK;
}
```







