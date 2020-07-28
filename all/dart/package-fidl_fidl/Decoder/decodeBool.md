
# decodeBool method



[bool](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/bool-class.html) decodeBool
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)



## Implementation

```dart
bool decodeBool(int offset) =&gt; data.getInt8(offset) != 0;
```


