
# closeHandles method

    *<Null safety>*


void closeHandles
()



## Implementation

```dart
void closeHandles() {
  for (int i = 0; i < handleInfos.length; ++i) {
    handleInfos[i].handle.close();
  }
}
```


