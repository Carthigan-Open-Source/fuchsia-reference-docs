


# register method




    *[<Null safety>](https://dart.dev/null-safety)*




void register
(int viewId, Future handler(dynamic call)?)





<p>Register a <code>MethodCall</code> handler for a given <code>viewId</code>.</p>



## Implementation

```dart
void register(
        int viewId, Future<dynamic> Function(MethodCall call)? handler) =>
    _callHandlers[viewId] = handler;
```







