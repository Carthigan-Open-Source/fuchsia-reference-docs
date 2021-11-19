


# claimMemory method








int claimMemory
(int size, int nextOutOfLineDepth)








## Implementation

```dart
int claimMemory(int size, int nextOutOfLineDepth) {
  if (nextOutOfLineDepth > _maxOutOfLineDepth) {
    throw FidlError('Exceeded maxOutOfLineDepth',
        FidlErrorCode.fidlExceededMaxOutOfLineDepth);
  }
  final int result = _nextOffset;
  _nextOffset += align(size);
  if (_nextOffset > data.lengthInBytes) {
    throw FidlError(
        'Cannot access out of range memory', FidlErrorCode.fidlTooFewBytes);
  }
  return result;
}
```







