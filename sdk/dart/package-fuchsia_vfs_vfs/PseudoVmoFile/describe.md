
# describe method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

dynamic describe
()
_override_

<p>Describes this node and exposes a duplicate of the underlying Vmo.</p>
<p>Returns null when vmoFn returns null or duplicate fails.</p>
<p>The function calls the passed callback.</p>

## Implementation

```dart
@override
NodeInfo describe() {
  final Vmo originalVmo = _vmoFn();
  final Vmo duplicatedVmo =
      originalVmo?.duplicate(ZX.RIGHTS_BASIC | ZX.RIGHT_READ | ZX.RIGHT_MAP);
  if (duplicatedVmo == null) {
    return NodeInfo.withFile(FileObject(event: null));
  }

  return NodeInfo.withVmofile(Vmofile(
      vmo: duplicatedVmo, offset: 0, length: duplicatedVmo.getSize().size));
}
```


