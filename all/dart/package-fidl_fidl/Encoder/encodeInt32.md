
# encodeInt32 method



void encodeInt32
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeInt32(int value, int offset) {
  _checkRange(value, -2147483648, 2147483647);
  data.setInt32(offset, value, Endian.little);
}
```


