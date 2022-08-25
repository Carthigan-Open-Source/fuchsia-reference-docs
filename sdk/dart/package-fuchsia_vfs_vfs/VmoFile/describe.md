


# describe method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

dynamic describe
()

_override_






## Implementation

```dart
@override
NodeInfo describe() {
  var vmo = _getVmoForDescription();
  if (vmo != null) {
    return NodeInfo.withVmofile(
        Vmofile(vmo: vmo, offset: 0, length: vmo.getSize().size));
  }
  return NodeInfo.withFile(FileObject(event: null));
}
```







