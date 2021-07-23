


# onPointerInjectionError method




    *[<Null safety>](https://dart.dev/null-safety)*




void onPointerInjectionError
()








## Implementation

```dart
@visibleForTesting
void onPointerInjectionError() {
  // Dispose the current instance of pointer injector. It gets recreated on
  // next viewStateChanged event.
  pointerInjector.dispose();
  _pointerInjector = null;
}
```







