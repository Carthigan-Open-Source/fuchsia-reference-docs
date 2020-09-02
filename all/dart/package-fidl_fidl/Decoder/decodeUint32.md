
# decodeUint32 method



[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) decodeUint32
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
int decodeUint32(int offset) => data.getUint32(offset, Endian.little);
```


