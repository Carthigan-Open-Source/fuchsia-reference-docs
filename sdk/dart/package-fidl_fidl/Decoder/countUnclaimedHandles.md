
# countUnclaimedHandles method

    *<Null safety>*


int countUnclaimedHandles
()



## Implementation

```dart
int countUnclaimedHandles() {
  return handleInfos.length - _nextHandle;
}
```


