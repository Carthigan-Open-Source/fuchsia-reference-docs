
# onDemand method



void onDemand
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, OnDemandRootFn rootNodeCallback)


<p>Mounts an <a href="../../package-fuchsia_inspect_inspect/Inspect-class.md">Inspect</a> file at <name>.inspect whose contents are
dynamically created by rootNodeCallback on each read.</name></p>
<p>If methods on this class are called multiple times with the same
name, a unique number will be appended to the name.</p>

## Implementation

```dart
static void onDemand(String name, OnDemandRootFn rootNodeCallback) {
  var context = StartupContext.fromStartupInfo();
  var directory = context.outgoing.diagnosticsDir();
  var fileName = _nextInstanceWithName(name);
  var pseudoVmoNode = PseudoVmoFile.readOnly(() {
    var writer = VmoWriter.withSize(vmoSize);
    rootNodeCallback(RootNode(writer));
    return writer.vmo;
  });

  directory.addNode(fileName, pseudoVmoNode);
}
```


