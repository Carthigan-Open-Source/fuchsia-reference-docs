
# SizedVmo.fromUint8List constructor




SizedVmo.fromUint8List([Uint8List](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/Uint8List-class.html) bytes)

<p>Constructs a VMO using the given <code>bytes</code>. The returned Vmo is read-only.</p>

## Implementation

```dart
factory SizedVmo.fromUint8List(Uint8List bytes) {
  HandleResult r = System.vmoCreate(bytes.length);
  if (r.status != ZX.OK) {
    throw ZxStatusException(r.status, getStringForStatus(r.status));
  }
  return SizedVmo(r.handle, bytes.length)
    ..write(bytes.buffer.asByteData());
}
```


