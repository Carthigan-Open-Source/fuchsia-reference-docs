
# SocketPair constructor




SocketPair([[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) options = Socket.STREAM])


## Implementation

```dart
factory SocketPair([int options = Socket.STREAM]) {
  final HandlePairResult result = System.socketCreate(options);
  if (result.status == ZX.OK) {
    return SocketPair._(
        result.status, Socket(result.first), Socket(result.second));
  } else {
    return SocketPair._(result.status, null, null);
  }
}
```


