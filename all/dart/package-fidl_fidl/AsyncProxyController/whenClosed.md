
# whenClosed property



[Future](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-async/Future-class.html)&lt;void> whenClosed
  
_inherited_

<p>A future that completes when the interface is closed.</p>

## Implementation

```dart
Future&lt;void&gt; get whenClosed {
  if (_currentState == InterfaceState.closed) {
    return Future.value();
  }
  return stateChanges.firstWhere((s) =&gt; s == InterfaceState.closed);
}
```


