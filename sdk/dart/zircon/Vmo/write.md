
# write method



[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) write
([ByteData](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-typed_data/ByteData-class.html) data, [[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) vmoOffset = 0])



## Implementation

```dart
int write(ByteData data, [int vmoOffset = 0]) {
  if (handle == null) {
    return ZX.ERR_INVALID_ARGS;
  }

  return System.vmoWrite(handle, vmoOffset, data);
}
```


