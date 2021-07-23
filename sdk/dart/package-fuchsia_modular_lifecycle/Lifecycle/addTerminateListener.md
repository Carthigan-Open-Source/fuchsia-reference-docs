


# addTerminateListener method




    *[<Null safety>](https://dart.dev/null-safety)*




bool addTerminateListener
(Future&lt;void> listener())





<p>Adds a terminate <code>listener</code> which will be called when the system starts to
shutdown this process. Returns <code>false</code> if this listener was already added.</p>



## Implementation

```dart
bool addTerminateListener(Future<void> Function() listener);
```







