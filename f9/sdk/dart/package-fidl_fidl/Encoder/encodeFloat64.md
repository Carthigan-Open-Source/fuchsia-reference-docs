


# encodeFloat64 method








void encodeFloat64
(double value, int offset)








## Implementation

```dart
void encodeFloat64(double value, int offset) {
  data.setFloat64(offset, value, Endian.little);
}
```







