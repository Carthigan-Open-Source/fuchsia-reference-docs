
# decodeFloat32 method



[double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) decodeFloat32
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
double decodeFloat32(int offset) => data.getFloat32(offset, Endian.little);
```


