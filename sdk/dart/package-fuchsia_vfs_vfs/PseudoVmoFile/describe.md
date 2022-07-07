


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
  final vmo = _getVmo();
  return NodeInfo.withVmofile(
      Vmofile(vmo: vmo, offset: 0, length: vmo.getSize().size));
}
```







