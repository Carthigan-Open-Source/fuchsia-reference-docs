
# requestFocus method

    *<Null safety>*


Future&lt;void> requestFocus
(int viewRef)


<p>Requests that focus be transferred to the remote Scene represented by
this connection.</p>

## Implementation

```dart
Future<void> requestFocus(int viewRef) async {
  return fuchsiaViewsService.requestFocus(viewRef);
}
```


