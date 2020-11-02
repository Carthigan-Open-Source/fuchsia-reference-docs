
# encodeFloat32 method

    *<Null safety>*


void encodeFloat32
(double value, int offset)



## Implementation

```dart
void encodeFloat32(double value, int offset) {
  data.setFloat32(offset, value, Endian.little);
}
```


