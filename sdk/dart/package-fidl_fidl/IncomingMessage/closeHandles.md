
# closeHandles method

    *<Null safety>*


void closeHandles
()
_inherited_


## Implementation

```dart
void closeHandles() {
  for (int i = 0; i < handles.length; ++i) {
    handles[i].close();
  }
}
```


