
# alloc method

    *<Null safety>*


int alloc
(int size)



## Implementation

```dart
int alloc(int size) {
  int offset = _extent;
  _claimMemory(_align(size));
  return offset;
}
```


