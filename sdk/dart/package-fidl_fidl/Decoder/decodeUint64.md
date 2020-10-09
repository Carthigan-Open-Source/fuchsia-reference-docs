
# decodeUint64 method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) decodeUint64
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
int decodeUint64(int offset) => data.getUint64(offset, Endian.little);
```


