
# handleCtrlError function

    *<Null safety>*


void handleCtrlError
(dynamic ctrl, String message)

<p>Calls close and signals the error on the ctrl.</p>

## Implementation

```dart
void handleCtrlError(dynamic ctrl, String message) {
  ctrl.proxyError(FidlError(message));
  ctrl.close();
}
```


