
# encodeInt64 method



void encodeInt64
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeInt64(int value, int offset) {
  data.setInt64(offset, value, Endian.little);
}
```


