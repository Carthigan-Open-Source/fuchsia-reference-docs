
# requestFocus method

    *<Null safety>*

- @override

Future&lt;void> requestFocus
([int _])
_override_

<p>Requests that focus be transferred to the remote Scene represented by
this connection.</p>

## Implementation

```dart
@override
Future<void> requestFocus([_]) async {
  assert(viewRef?.reference != null && _ == null);
  return super.requestFocus(viewRef!.reference.handle!.handle);
}
```


