
# claimHandle method

    *<Null safety>*


[Handle](../../zircon/Handle-class.md) claimHandle
()



## Implementation

```dart
Handle claimHandle() {
  if (_nextHandle >= handles.length) {
    throw FidlError(
        'Cannot access out of range handle', FidlErrorCode.fidlTooFewHandles);
  }
  return handles[_nextHandle++];
}
```


