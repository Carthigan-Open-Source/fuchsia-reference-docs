
# alloc method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) alloc
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size)



## Implementation

```dart
int alloc(int size) {
  int offset = _extent;
  _claimMemory(_align(size));
  return offset;
}
```


