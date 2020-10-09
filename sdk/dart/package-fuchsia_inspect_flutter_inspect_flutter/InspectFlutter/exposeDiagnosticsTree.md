
# exposeDiagnosticsTree method



void exposeDiagnosticsTree
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name)


<p>Mounts an <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> file at name.inspect to the hub that exposes the root
diagnostic hierarchy for this component.</p>

## Implementation

```dart
static void exposeDiagnosticsTree(String name) {
  Inspect.onDemand(name, (Node inspectMountRoot) {
    var diagnosticsRoot =
        WidgetsBinding.instance.renderViewElement.toDiagnosticsNode();
    inspectFromDiagnostic(diagnosticsRoot, inspectMountRoot);
  });
}
```


