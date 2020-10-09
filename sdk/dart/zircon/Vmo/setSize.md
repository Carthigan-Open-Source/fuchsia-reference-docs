
# setSize method



[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) setSize
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size)



## Implementation

```dart
int setSize(int size) {
  if (handle == null || size < 0) {
    return ZX.ERR_INVALID_ARGS;
  }

  return System.vmoSetSize(handle, size);
}
```


