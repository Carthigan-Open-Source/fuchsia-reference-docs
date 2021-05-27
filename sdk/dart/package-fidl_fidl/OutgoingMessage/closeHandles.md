
# closeHandles method

    *<Null safety>*


void closeHandles
()



## Implementation

```dart
void closeHandles() {
  for (int i = 0; i < handles.length; ++i) {
    handles[i].close();
  }
}
```


