
# clearListeners method

    *<Null safety>*


void clearListeners
()



## Implementation

```dart
void clearListeners() {
  if (hierarchicalLoggingEnabled || parent == null) {
    if (_controller != null) {
      _controller.close();
      _controller = null;
    }
  } else {
    root.clearListeners();
  }
}
```


