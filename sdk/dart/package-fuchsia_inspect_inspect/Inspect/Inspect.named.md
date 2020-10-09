
# Inspect.named constructor




Inspect.named([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)

<p>Returns a new <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> object at <name>.inspect
If called multiple times with the same name within a process, a unique
number will be appended, though any existing file will be overwritten.</name></p>
<p>Example:
Inspect.named('test');
Inspect.named('test');
Results in "test.inspect" and "test_2.inspect"</p>

## Implementation

```dart
factory Inspect.named(String name) {
  var context = StartupContext.fromStartupInfo();
  var writer = VmoWriter.withSize(vmoSize);
  var fileName = _nextInstanceWithName(name);
  return InspectImpl(context.outgoing.diagnosticsDir(), fileName, writer);
}
```


