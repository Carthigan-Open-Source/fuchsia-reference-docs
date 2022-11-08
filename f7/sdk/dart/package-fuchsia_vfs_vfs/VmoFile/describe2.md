


# describe2 method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

dynamic describe2
(dynamic query)

_override_






## Implementation

```dart
@override
ConnectionInfo describe2(ConnectionInfoQuery query) {
  var vmo = _getVmoForDescription();
  if (vmo != null) {
    return ConnectionInfo(
        representation: Representation.withMemory(MemoryInfo(
            buffer: Range(vmo: vmo, offset: 0, size: vmo.getSize().size))));
  }
  return ConnectionInfo(representation: Representation.withFile(FileInfo()));
}
```







