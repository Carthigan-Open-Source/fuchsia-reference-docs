
# readInt64 method


- @override

[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) readInt64
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)


<p>Reads int64 from VMO.</p>

## Implementation

```dart
@override
int readInt64(int offset) =&gt; bytes.getInt64(offset, Endian.little);
```


