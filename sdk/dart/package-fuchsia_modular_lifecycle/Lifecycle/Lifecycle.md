
# Lifecycle constructor




Lifecycle()

<p>Initializes the shared <a href="../../package-fuchsia_modular_lifecycle/Lifecycle-class.md">Lifecycle</a> instance</p>

## Implementation

```dart
factory Lifecycle() {
  return _lifecycle ??= LifecycleImpl(exitHandler: fuchsia.exit);
}
```


