
# map method



[Uint8List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html) map
()


<p>Maps the Vmo into the process's root vmar, and returns it as a typed data
array.</p>
<p>The returned <a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html">Uint8List</a> is read-only. Attempts to write to it will
result in an UnsupportedError exception.</p>

## Implementation

```dart
Uint8List map() {
  if (handle == null) {
    const int status = ZX.ERR_INVALID_ARGS;
    throw ZxStatusException(status, getStringForStatus(status));
  }
  MapResult r = System.vmoMap(handle);
  if (r.status != ZX.OK) {
    throw ZxStatusException(r.status, getStringForStatus(r.status));
  }
  return UnmodifiableUint8ListView(r.data);
}
```


