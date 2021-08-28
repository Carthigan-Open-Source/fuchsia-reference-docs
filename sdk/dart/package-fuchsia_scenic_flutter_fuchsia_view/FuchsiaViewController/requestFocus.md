


# requestFocus method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;void> requestFocus
(int viewRef)





<p>Requests that focus be transferred to the remote Scene represented by
this connection.</p>



## Implementation

```dart
Future<void> requestFocus(int viewRef) async {
  return FocusState.instance.requestFocus(viewRef);
}
```







