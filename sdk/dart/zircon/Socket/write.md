
# write method



[WriteResult](../../zircon/WriteResult-class.md) write
([ByteData](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-typed_data/ByteData-class.html) data, [[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options = 0])



## Implementation

```dart
WriteResult write(ByteData data, [int options = 0]) {
  if (handle == null) {
    return const WriteResult(ZX.ERR_INVALID_ARGS);
  }

  return System.socketWrite(handle, data, options);
}
```


