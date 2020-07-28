
# Inspect constructor




Inspect()

<p>Returns a singleton <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> instance at root.inspect</p>

## Implementation

```dart
factory Inspect() {
  if (_singleton == null) {
    var context = StartupContext.fromStartupInfo();
    var writer = VmoWriter.withSize(vmoSize);
    _singleton = InspectImpl(
        context.outgoing.diagnosticsDir(), &#39;root.inspect&#39;, writer);
  }
  return _singleton;
}
```


