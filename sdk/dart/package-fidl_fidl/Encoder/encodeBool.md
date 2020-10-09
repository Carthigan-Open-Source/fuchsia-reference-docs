
# encodeBool method



void encodeBool
([bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) value, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
void encodeBool(bool value, int offset) {
  data.setInt8(offset, value ? 1 : 0);
}
```


