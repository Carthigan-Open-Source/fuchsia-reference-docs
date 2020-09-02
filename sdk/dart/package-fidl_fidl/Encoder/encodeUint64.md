
# encodeUint64 method



void encodeUint64
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeUint64(int value, int offset) {
  data.setUint64(offset, value, Endian.little);
}
```


