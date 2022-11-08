


# encodeInt16 method








void encodeInt16
(int value, int offset)








## Implementation

```dart
void encodeInt16(int value, int offset) {
  _checkRange(value, -32768, 32767);
  data.setInt16(offset, value, Endian.little);
}
```







