
# decodeInt16 method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) decodeInt16
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
int decodeInt16(int offset) => data.getInt16(offset, Endian.little);
```


