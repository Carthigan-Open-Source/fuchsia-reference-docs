


# pointerInjector property




    *[<Null safety>](https://dart.dev/null-safety)*




PointerInjector pointerInjector
  




<p>Returns the <code>PointerInjector</code> instance used by this connection.</p>



## Implementation

```dart
@visibleForTesting
PointerInjector get pointerInjector => _pointerInjector ??=
    PointerInjector.fromSvcPath(onError: onPointerInjectionError);
```








