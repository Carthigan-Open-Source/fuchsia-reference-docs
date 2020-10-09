
# duplicate method



[Vmo](../../zircon/Vmo-class.md) duplicate
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) rights)


<p>Duplicate this <a href="../../zircon/Vmo-class.md">Vmo</a> with the given rights.</p>

## Implementation

```dart
Vmo duplicate(int rights) {
  return Vmo(handle.duplicate(rights));
}
```


