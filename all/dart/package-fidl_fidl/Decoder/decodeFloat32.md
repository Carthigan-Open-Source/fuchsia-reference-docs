
# decodeFloat32 method

    *<Null safety>*


double decodeFloat32
(int offset)



## Implementation

```dart
double decodeFloat32(int offset) => data.getFloat32(offset, Endian.little);
```


