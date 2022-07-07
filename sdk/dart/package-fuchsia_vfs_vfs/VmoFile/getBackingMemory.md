


# getBackingMemory method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

[Vmo](../../zircon/Vmo-class.md) getBackingMemory
(dynamic flags)

_override_






## Implementation

```dart
@override
Vmo getBackingMemory(VmoFlags flags) {
  final vmo = _getVmo();
  if (vmo != null) {
    return vmo;
  }
  throw fidl.MethodException(ZX.ERR_NOT_SUPPORTED);
}
```







