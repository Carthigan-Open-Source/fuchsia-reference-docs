
# encodeUint16 method

    *<Null safety>*


void encodeUint16
(int value, int offset)



## Implementation

```dart
void encodeUint16(int value, int offset) {
  _checkRange(value, 0, 65535);
  data.setUint16(offset, value, Endian.little);
}
```


