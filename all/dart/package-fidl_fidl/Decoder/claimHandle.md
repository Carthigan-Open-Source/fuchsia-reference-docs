
# claimHandle method



[Handle](../../zircon/Handle-class.md) claimHandle
()



## Implementation

```dart
Handle claimHandle() {
  if (_nextHandle &gt;= handles.length) {
    throw FidlError(&#39;Cannot access out of range handle&#39;);
  }
  return handles[_nextHandle++];
}
```


