
# decode method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[UnknownRawData](../../package-fidl_fidl/UnknownRawData-class.md) decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
UnknownRawData decode(Decoder decoder, int offset) {
  final Uint8List data = Uint8List(numBytes);
  for (var i = 0; i < numBytes; i++) {
    data[i] = decoder.decodeUint8(offset + i);
  }
  final handles = List<Handle>(numHandles);
  for (var i = 0; i < numHandles; i++) {
    handles[i] = decoder.claimHandle();
  }
  return UnknownRawData(data, handles);
}
```


