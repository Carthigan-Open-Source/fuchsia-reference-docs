
# whenBound property



[Future](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Future-class.html)&lt;void> whenBound
  
_inherited_

<p>A future that completes when the interface becomes bound.</p>

## Implementation

```dart
Future&lt;void&gt; get whenBound {
  if (_currentState == InterfaceState.unbound) {
    return stateChanges.firstWhere((s) =&gt; s == InterfaceState.bound);
  }
  if (_currentState == InterfaceState.bound) {
    return Future.value();
  }
  return Future.error(
      FidlStateException(&#39;Interface will never become bound&#39;));
}
```


