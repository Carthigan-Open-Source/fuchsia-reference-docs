
# writeInt64Direct method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void writeInt64Direct
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) offset, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) value)


<p>Writes int64 directly to VMO for immediate visibility.</p>

## Implementation

```dart
@override
void writeInt64Direct(int offset, int value) => writeInt64(offset, value);
```


