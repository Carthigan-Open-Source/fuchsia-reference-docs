
# requestFocus method

    *<Null safety>*


Future&lt;void> requestFocus
(int viewRef)


<p>Requests that focus be transferred to the remote Scene represented by
this connection.</p>

## Implementation

```dart
Future<void> requestFocus(int viewRef) async {
  final args = <String, dynamic>{
    'viewRef': viewRef,
  };

  final result = await FuchsiaViewsService.instance.platformViewChannel
      .invokeMethod('View.requestFocus', args);
  // Throw OSError if result is non-zero.
  if (result != 0) {
    throw OSError(
      'Failed to request focus for view: $viewRef with $result',
      result,
    );
  }
}
```


