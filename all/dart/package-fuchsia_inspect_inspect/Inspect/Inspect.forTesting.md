
# Inspect.forTesting constructor

    *<Null safety>*



Inspect.forTesting([FakeVmoHolder](../../package-fuchsia_inspect_testing/FakeVmoHolder-class.md) vmo)

<p>Returns a new <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> object at root.inspect backed by a fake VMO
intended for unit testing inspect integrations, so that they can run as
host tests.</p>

## Implementation

```dart
factory Inspect.forTesting(FakeVmoHolder vmo) {
  // TODO(fxb/68973): Don't serve after soft transition.
  return InspectImpl(VmoWriter.withVmo(vmo))
    ..serve(StartupContext.fromStartupInfo().outgoing);
}
```


