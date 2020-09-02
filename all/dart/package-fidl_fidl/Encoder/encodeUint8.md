
# encodeUint8 method



void encodeUint8
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeUint8(int value, int offset) {
  _checkRange(value, 0, 255);
  data.setUint8(offset, value);
}
```


