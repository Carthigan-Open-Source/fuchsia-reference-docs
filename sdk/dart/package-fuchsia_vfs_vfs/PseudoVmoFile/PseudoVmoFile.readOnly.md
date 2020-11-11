
# PseudoVmoFile.readOnly constructor

    *<Null safety>*



PseudoVmoFile.readOnly([VmoFn](../../package-fuchsia_vfs_vfs/VmoFn.md) _vmoFn)

<p>Constructor for read-only <code>Vmo</code></p>
<p>Throws Exception if _vmoFn is null.</p>
<p>Resulting PseudoVmoFile returns nothing when read as a regular file.</p>

## Implementation

```dart
PseudoVmoFile.readOnly(this._vmoFn) : super.readOnly(() => Uint8List(0)) {
  ArgumentError.checkNotNull(_vmoFn, 'Vmo Function');
}
```


