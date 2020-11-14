
# map method

    *<Null safety>*


Uint8List map
()


<p>Maps the Vmo into the process's root vmar, and returns it as a typed data
array.</p>
<p>The returned <code>Uint8List</code> is read-only. Attempts to write to it will
result in an UnsupportedError exception.</p>

## Implementation

```dart
Uint8List map() {
  if (handle == null) {
    const int status = ZX.ERR_INVALID_ARGS;
    throw ZxStatusException(status, getStringForStatus(status));
  }
  MapResult r = System.vmoMap(handle!);
  if (r.status != ZX.OK) {
    throw ZxStatusException(r.status, getStringForStatus(r.status));
  }
  return UnmodifiableUint8ListView(r.data);
}
```


