


# writeInt64 method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

void writeInt64
(int offset, int value)





<p>Writes int64 to VMO.</p>



## Implementation

```dart
@override
void writeInt64(int offset, int value) =>
    bytes.setInt64(offset, value, Endian.little);
```







