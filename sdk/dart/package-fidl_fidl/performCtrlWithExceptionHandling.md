


# performCtrlWithExceptionHandling function










void performCtrlWithExceptionHandling
(String name, dynamic ctrl, void work(), String type)



<p>Wraps work with common try/catch behaviour and timeline events.</p>



## Implementation

```dart
void performCtrlWithExceptionHandling(
    String name, dynamic ctrl, void Function() work, String type) {
  try {
    Timeline.startSync(name);
    work();
  } catch (_e) {
    ctrl.proxyError(FidlError('Exception handling $type $name: $_e'));
    rethrow;
  } finally {
    Timeline.finishSync();
  }
}
```







