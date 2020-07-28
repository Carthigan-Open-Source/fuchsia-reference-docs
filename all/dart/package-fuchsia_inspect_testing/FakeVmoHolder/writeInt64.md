
# writeInt64 method


- @override

void writeInt64
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) value)


<p>Writes int64 to VMO.</p>

## Implementation

```dart
@override
void writeInt64(int offset, int value) =&gt;
    bytes.setInt64(offset, value, Endian.little);
```


