
# encodeFloat32 method



void encodeFloat32
([double](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/double-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeFloat32(double value, int offset) {
  data.setFloat32(offset, value, Endian.little);
}
```


