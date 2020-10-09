
# encodeUint16 method



void encodeUint16
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeUint16(int value, int offset) {
  _checkRange(value, 0, 65535);
  data.setUint16(offset, value, Endian.little);
}
```


