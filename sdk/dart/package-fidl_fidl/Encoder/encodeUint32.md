
# encodeUint32 method



void encodeUint32
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeUint32(int value, int offset) {
  _checkRange(value, 0, 4294967295);
  data.setUint32(offset, value, Endian.little);
}
```


