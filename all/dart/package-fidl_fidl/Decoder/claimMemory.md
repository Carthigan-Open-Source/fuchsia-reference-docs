
# claimMemory method



[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) claimMemory
([int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) size)



## Implementation

```dart
int claimMemory(int size) {
  final int result = _nextOffset;
  _nextOffset += _align(size);
  if (_nextOffset &gt; data.lengthInBytes) {
    throw FidlError(&#39;Cannot access out of range memory&#39;);
  }
  return result;
}
```


