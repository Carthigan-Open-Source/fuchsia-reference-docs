
# claimMemory method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) claimMemory
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size)



## Implementation

```dart
int claimMemory(int size) {
  final int result = _nextOffset;
  _nextOffset += _align(size);
  if (_nextOffset > data.lengthInBytes) {
    throw FidlError('Cannot access out of range memory');
  }
  return result;
}
```


