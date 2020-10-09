
# decodeFloat64 method



[double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) decodeFloat64
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
double decodeFloat64(int offset) => data.getFloat64(offset, Endian.little);
```


