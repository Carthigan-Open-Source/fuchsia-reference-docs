
# decodeFloat64 method

    *<Null safety>*


double decodeFloat64
(int offset)



## Implementation

```dart
double decodeFloat64(int offset) => data.getFloat64(offset, Endian.little);
```


