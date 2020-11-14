
# whenClosed property

    *<Null safety>*


Future&lt;void> whenClosed
  
_inherited_

<p>A future that completes when the interface is closed.</p>

## Implementation

```dart
Future<void> get whenClosed {
  if (_currentState == InterfaceState.closed) {
    return Future.value();
  }
  return stateChanges.firstWhere((s) => s == InterfaceState.closed);
}
```


