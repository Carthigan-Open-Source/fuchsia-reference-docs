
# encodeUint32 method

    *<Null safety>*


void encodeUint32
(int value, int offset)



## Implementation

```dart
void encodeUint32(int value, int offset) {
  _checkRange(value, 0, 4294967295);
  data.setUint32(offset, value, Endian.little);
}
```


