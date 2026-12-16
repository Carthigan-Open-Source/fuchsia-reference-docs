


# countUnclaimedBytes method








int countUnclaimedBytes
()








## Implementation

```dart
int countUnclaimedBytes() {
  return data.lengthInBytes - _nextOffset;
}
```







