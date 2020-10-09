
# lookup method



[Vnode](../../package-fuchsia_vfs_vfs/Vnode-class.md) lookup
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)


<p>Looks up a node for given <code>name</code>.</p>
<p>Returns <code>null</code> if no node if found.</p>

## Implementation

```dart
Vnode lookup(String name) {
  var v = _entries[name];
  if (v != null) {
    return v.node;
  }
  return null;
}
```


