
# decodeUint16 method



[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) decodeUint16
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
int decodeUint16(int offset) => data.getUint16(offset, Endian.little);
```


