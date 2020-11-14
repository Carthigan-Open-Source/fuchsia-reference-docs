
# bind method

    *<Null safety>*


void bind
([Socket](../../zircon/Socket-class.md) socket)



## Implementation

```dart
void bind(Socket socket) {
  if (isBound) {
    throw ZirconApiError('SocketReader is already bound.');
  }
  _socket = socket;
  _asyncWait();
}
```


