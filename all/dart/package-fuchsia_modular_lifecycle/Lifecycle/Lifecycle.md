
# Lifecycle constructor

    *<Null safety>*



Lifecycle()

<p>Obtains an instance of the shared <a href="../../package-fuchsia_modular_lifecycle/Lifecycle-class.md">Lifecycle</a> instance.</p>

## Implementation

```dart
factory Lifecycle() {
  // TODO(fxbug.dev/72277): Require _singleton after soft transition.
  return _singleton ??= LifecycleImpl(
    outgoing: StartupContext.fromStartupInfo().outgoing,
    exitHandler: fuchsia.exit,
  );
  // if (_singleton == null) {
  //   throw Exception(
  //       'Attempted to construct Lifecycle before lifecycle events have been enabled. '
  //       'Ensure that Lifecycle.enableLifecycleEvents is called first.');
  // } else {
  //   return _singleton;
  // }
}
```


