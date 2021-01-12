
# Inspect.forTesting constructor

    *<Null safety>*



Inspect.forTesting([FakeVmoHolder](../../package-fuchsia_inspect_testing/FakeVmoHolder-class.md) vmo, String name)

<p>Returns a new <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> object at <name>.inspect backed by a fake VMO
intended for unit testing inspect integrations, so that they can run as
host tests.</name></p>

## Implementation

```dart
factory Inspect.forTesting(FakeVmoHolder vmo, String name) {
  final writer = VmoWriter.withVmo(vmo);
  final fileName = _nextInstanceWithName(name);
  final context = StartupContext.fromStartupInfo();
  return InspectImpl(context.outgoing.debugDir(), fileName, writer);
}
```


