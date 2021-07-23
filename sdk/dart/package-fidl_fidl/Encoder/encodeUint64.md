


# encodeUint64 method








void encodeUint64
(int value, int offset)








## Implementation

```dart
void encodeUint64(int value, int offset) {
  data.setUint64(offset, value, Endian.little);
}
```







