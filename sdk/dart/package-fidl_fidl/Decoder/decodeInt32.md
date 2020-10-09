
# decodeInt32 method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) decodeInt32
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
int decodeInt32(int offset) => data.getInt32(offset, Endian.little);
```


