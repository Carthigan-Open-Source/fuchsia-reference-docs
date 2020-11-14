
# unbind method

    *<Null safety>*


[Socket](../../zircon/Socket-class.md)? unbind
()



## Implementation

```dart
Socket? unbind() {
  if (!isBound) {
    throw ZirconApiError('SocketReader is not bound');
  }
  _waiter.cancel();
  final Socket? result = _socket;
  _socket = null;
  return result;
}
```


