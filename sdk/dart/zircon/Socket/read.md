
# read method



[ReadResult](../../zircon/ReadResult-class.md) read
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) numBytes)



## Implementation

```dart
ReadResult read(int numBytes) {
  if (handle == null) {
    return const ReadResult(ZX.ERR_INVALID_ARGS);
  }

  return System.socketRead(handle, numBytes);
}
```


