
# encodeInt32 method

    *<Null safety>*


void encodeInt32
(int value, int offset)



## Implementation

```dart
void encodeInt32(int value, int offset) {
  _checkRange(value, -2147483648, 2147483647);
  data.setInt32(offset, value, Endian.little);
}
```


