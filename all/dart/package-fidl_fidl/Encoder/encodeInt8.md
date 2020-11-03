
# encodeInt8 method

    *<Null safety>*


void encodeInt8
(int value, int offset)



## Implementation

```dart
void encodeInt8(int value, int offset) {
  _checkRange(value, -128, 127);
  data.setInt8(offset, value);
}
```


