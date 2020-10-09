
# decodeInt64 method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) decodeInt64
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
int decodeInt64(int offset) => data.getInt64(offset, Endian.little);
```


