
# addTerminateListener method



[bool](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/bool-class.html) addTerminateListener
([Future](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Future-class.html)&lt;void> listener())


<p>Adds a terminate <code>listener</code> which will be called when the system starts to
shutdown this process. Returns <code>false</code> if this listener was already added.</p>

## Implementation

```dart
bool addTerminateListener(Future&lt;void&gt; Function() listener);
```


