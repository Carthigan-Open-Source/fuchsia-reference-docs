
# countUnclaimedHandles method

    *<Null safety>*


int countUnclaimedHandles
()



## Implementation

```dart
int countUnclaimedHandles() {
  return handles.length - _nextHandle;
}
```


