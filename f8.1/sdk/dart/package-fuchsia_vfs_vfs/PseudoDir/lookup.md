


# lookup method




    *[<Null safety>](https://dart.dev/null-safety)*




[Vnode](../../package-fuchsia_vfs_vfs/Vnode-class.md)? lookup
(String name)





<p>Looks up a node for given <code>name</code>.</p>
<p>Returns <code>null</code> if no node if found.</p>



## Implementation

```dart
Vnode? lookup(String name) {
  final v = _entries[name];
  if (v != null) {
    return v.node;
  }
  return null;
}
```







