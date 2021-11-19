


# countUnclaimedMemory method








int countUnclaimedMemory
()








## Implementation

```dart
int countUnclaimedMemory() {
  return data.lengthInBytes - _nextOffset;
}
```







