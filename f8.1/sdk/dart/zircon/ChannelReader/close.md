


# close method








void close
()








## Implementation

```dart
void close() {
  if (!isBound) {
    return;
  }
  _waiter!.cancel();
  _channel!.close();
  _channel = null;
}
```







