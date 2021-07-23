


# deregister method




    *[<Null safety>](https://dart.dev/null-safety)*




void deregister
(int viewId)





<p>Deregister existing <code>MethodCall</code> handler for a given <code>viewId</code>.</p>



## Implementation

```dart
void deregister(int viewId) => _callHandlers.remove(viewId);
```







