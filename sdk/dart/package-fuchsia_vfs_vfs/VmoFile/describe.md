
# describe method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

dynamic describe
()
_override_

<p>Describes this node. Returns null on error.</p>

## Implementation

```dart
@override
NodeInfo describe() {
  if (_sharingMode == VmoSharingMode.shareDuplicate) {
    final Vmo duplicatedVmo =
        _vmo.duplicate(ZX.RIGHTS_BASIC | ZX.RIGHT_READ | ZX.RIGHT_MAP);

    if (duplicatedVmo != null) {
      return NodeInfo.withVmofile(Vmofile(
          vmo: duplicatedVmo, offset: 0, length: _vmo.getSize().size));
    }
  }

  return NodeInfo.withFile(FileObject(event: null));
}
```


