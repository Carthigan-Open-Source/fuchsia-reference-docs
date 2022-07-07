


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
  final vmo = _getVmo();
  return ConnectionInfo(
      representation: Representation.withMemory(MemoryInfo(
          buffer: Range(vmo: vmo, offset: 0, size: vmo.getSize().size))));
}
```







