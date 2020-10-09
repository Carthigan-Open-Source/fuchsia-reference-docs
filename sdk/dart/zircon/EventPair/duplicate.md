
# duplicate method



[EventPair](../../zircon/EventPair-class.md) duplicate
([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) rights)


<p>Duplicate this <a href="../../zircon/EventPair-class.md">EventPair</a> with the given rights.</p>

## Implementation

```dart
EventPair duplicate(int rights) {
  return EventPair(handle.duplicate(rights));
}
```


