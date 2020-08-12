
# requestFocus method



void requestFocus
()


<p>Requests that focus be transferred to the remote Scene represented by
this connection.</p>

## Implementation

```dart
void requestFocus() {
  assert(viewRef != null);
  final args = <String, dynamic>{'viewRef': viewRef.reference.handle.handle};
  _platformViewChannel.invokeMethod('View.requestFocus', args);
}
```


