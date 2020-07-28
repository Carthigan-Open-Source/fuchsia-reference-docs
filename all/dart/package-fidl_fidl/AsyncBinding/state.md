
# state property



[InterfaceState](../../package-fidl_fidl/InterfaceState-class.md) state
  
_inherited_

<p>Gets the current state.</p>

## Implementation

```dart
InterfaceState get state =&gt; _currentState;
```

state=
([InterfaceState](../../package-fidl_fidl/InterfaceState-class.md) newState)  
_@protected, inherited_

<p>Change the state.</p>

## Implementation

```dart
@protected
set state(InterfaceState newState) {
  if (_currentState == newState) {
    &#47;&#47; No change.
    return;
  }
  if (newState.index &lt; _currentState.index) {
    throw FidlStateException(
        &quot;Can&#39;t change InterfaceState from $_currentState to $newState.&quot;);
  }
  _currentState = newState;
  _streamController.add(newState);
}
```

