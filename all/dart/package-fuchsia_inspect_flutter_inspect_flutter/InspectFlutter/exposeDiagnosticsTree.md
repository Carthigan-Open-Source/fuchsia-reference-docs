
# exposeDiagnosticsTree method

    *<Null safety>*


void exposeDiagnosticsTree
(String name)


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


