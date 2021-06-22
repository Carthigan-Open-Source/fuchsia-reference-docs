
# pointerInjector property

    *<Null safety>*


PointerInjector pointerInjector
  
_@visibleForTesting_

<p>Returns the <code>PointerInjector</code> instance used by this connection.</p>

## Implementation

```dart
@visibleForTesting
PointerInjector get pointerInjector => _pointerInjector ??=
    PointerInjector.fromSvcPath(onError: onPointerInjectionError);
```


