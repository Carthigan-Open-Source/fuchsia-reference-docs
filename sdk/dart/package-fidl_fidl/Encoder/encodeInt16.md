
# encodeInt16 method



void encodeInt16
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeInt16(int value, int offset) {
  _checkRange(value, -32768, 32767);
  data.setInt16(offset, value, Endian.little);
}
```


