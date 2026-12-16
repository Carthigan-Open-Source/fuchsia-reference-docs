


# decode method







- @override

[UnknownRawData](../../package-fidl_fidl/UnknownRawData-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
UnknownRawData decode(Decoder decoder, int offset, int depth) {
  final Uint8List data = Uint8List(numBytes);
  for (var i = 0; i < numBytes; i++) {
    data[i] = decoder.decodeUint8(offset + i);
  }
  final handleInfos = List<HandleInfo>.unmodifiable(
      Iterable<HandleInfo>.generate(
          numHandles, (int i) => decoder.claimHandle()));
  return UnknownRawData(
      data, handleInfos.map((handleInfo) => handleInfo.handle).toList());
}
```







