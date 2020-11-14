
# duplicate method

    *<Null safety>*


[EventPair](../../zircon/EventPair-class.md) duplicate
(int rights)


<p>Duplicate this <a href="../../zircon/EventPair-class.md">EventPair</a> with the given rights.</p>

## Implementation

```dart
EventPair duplicate(int rights) {
  return EventPair(handle!.duplicate(rights));
}
```


