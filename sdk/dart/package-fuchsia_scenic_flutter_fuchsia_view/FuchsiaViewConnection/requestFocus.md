


# requestFocus method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

Future&lt;void> requestFocus
([int _ = 0])

_override_



<p>Requests that focus be transferred to the remote Scene represented by
this connection.</p>



## Implementation

```dart
@override
Future<void> requestFocus([int _ = 0]) async {
  assert(viewRef?.reference != null && _ == 0);
  return super.requestFocus(viewRef!.reference.handle!.handle);
}
```







