
# setSize method

    *<Null safety>*


int setSize
(int size)



## Implementation

```dart
int setSize(int size) {
  if (handle == null || size < 0) {
    return ZX.ERR_INVALID_ARGS;
  }

  return System.vmoSetSize(handle!, size);
}
```


