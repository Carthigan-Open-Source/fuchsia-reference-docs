
# encodeFloat64 method



void encodeFloat64
([double](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/double-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeFloat64(double value, int offset) {
  data.setFloat64(offset, value, Endian.little);
}
```


