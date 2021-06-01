
# closeHandles method

    *<Null safety>*


void closeHandles
()



## Implementation

```dart
void closeHandles() {
  for (int i = 0; i < handleDispositions.length; ++i) {
    handleDispositions[i].handle.close();
  }
}
```


