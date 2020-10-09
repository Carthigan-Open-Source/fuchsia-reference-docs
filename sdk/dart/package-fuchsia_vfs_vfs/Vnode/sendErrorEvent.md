
# sendErrorEvent method



void sendErrorEvent
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) flags, [int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) status, [InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md) request)


<p>Create a error node to send onOpen event with failure status.</p>

## Implementation

```dart
void sendErrorEvent(int flags, int status, InterfaceRequest<Node> request) {
  if ((flags & openFlagDescribe) != 0) {
    var e = ErrorNodeForSendingEvent(status, _removeErrorNode, request);
    _errorNodes.add(e);
  } else {
    request.close();
  }
}
```


