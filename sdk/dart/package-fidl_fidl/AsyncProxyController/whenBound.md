
# whenBound property



[Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void> whenBound
  
_inherited_

<p>A future that completes when the interface becomes bound.</p>

## Implementation

```dart
Future<void> get whenBound {
  if (_currentState == InterfaceState.unbound) {
    return stateChanges.firstWhere((s) => s == InterfaceState.bound);
  }
  if (_currentState == InterfaceState.bound) {
    return Future.value();
  }
  return Future.error(
      FidlStateException('Interface will never become bound'));
}
```


