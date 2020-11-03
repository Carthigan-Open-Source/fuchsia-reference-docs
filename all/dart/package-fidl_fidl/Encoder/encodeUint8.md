
# encodeUint8 method

    *<Null safety>*


void encodeUint8
(int value, int offset)



## Implementation

```dart
void encodeUint8(int value, int offset) {
  _checkRange(value, 0, 255);
  data.setUint8(offset, value);
}
```


