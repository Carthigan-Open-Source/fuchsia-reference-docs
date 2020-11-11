
# sendErrorEvent method

    *<Null safety>*


void sendErrorEvent
(int flags, int status, dynamic request)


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


