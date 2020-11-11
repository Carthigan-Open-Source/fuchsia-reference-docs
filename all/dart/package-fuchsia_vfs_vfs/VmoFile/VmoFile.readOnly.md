
# VmoFile.readOnly constructor

    *<Null safety>*



VmoFile.readOnly(dynamic _vmo, [VmoSharingMode](../../package-fuchsia_vfs_vfs/VmoSharingMode-class.md) _sharingMode)

<p>Constructor for read-only <code>Vmo</code></p>

## Implementation

```dart
VmoFile.readOnly(this._vmo, this._sharingMode)
    : assert(_vmo != null),
      super.readOnly(() {
        int size = _vmo.getSize().size;
        return _vmo.read(size).bytesAsUint8List();
      }) {
  if (_vmo == null) {
    throw Exception('Vmo cannot be null');
  }
}
```


