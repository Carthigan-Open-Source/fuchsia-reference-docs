


# PseudoVmoFile.readOnly constructor




    *[<Null safety>](https://dart.dev/null-safety)*



PseudoVmoFile.readOnly([VmoFn](../../package-fuchsia_vfs_vfs/VmoFn.md)? _vmoFn)


<p>Constructor for read-only <a href="../../zircon/Vmo-class.md">Vmo</a></p>
<p>Throws Exception if _vmoFn is null.</p>
<p>Resulting PseudoVmoFile returns nothing when read as a regular file.</p>



## Implementation

```dart
PseudoVmoFile.readOnly(this._vmoFn) : super.readOnly(() => Uint8List(0)) {
  ArgumentError.checkNotNull(_vmoFn, 'Vmo Function');
}
```







