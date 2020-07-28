
# unbind method



[Socket](../../zircon/Socket-class.md) unbind
()



## Implementation

```dart
Socket unbind() {
  if (!isBound) {
    throw ZirconApiError(&#39;SocketReader is not bound&#39;);
  }
  _waiter.cancel();
  final Socket result = _socket;
  _socket = null;
  return result;
}
```


