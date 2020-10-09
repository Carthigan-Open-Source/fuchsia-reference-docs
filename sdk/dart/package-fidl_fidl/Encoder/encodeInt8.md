
# encodeInt8 method



void encodeInt8
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeInt8(int value, int offset) {
  _checkRange(value, -128, 127);
  data.setInt8(offset, value);
}
```


