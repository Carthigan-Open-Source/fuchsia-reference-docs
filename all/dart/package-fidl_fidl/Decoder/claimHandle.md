
# claimHandle method



[Handle](../../zircon/Handle-class.md) claimHandle
()



## Implementation

```dart
Handle claimHandle() {
  if (_nextHandle >= handles.length) {
    throw FidlError('Cannot access out of range handle');
  }
  return handles[_nextHandle++];
}
```


