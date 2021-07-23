


# readInt64 method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

int readInt64
(int offset)





<p>Reads int64 from VMO.</p>



## Implementation

```dart
@override
int readInt64(int offset) => bytes.getInt64(offset, Endian.little);
```







