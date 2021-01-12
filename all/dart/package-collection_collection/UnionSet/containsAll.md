
# containsAll method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L90)
    *<Null safety>*


bool containsAll
(Iterable&lt;Object?> other)
_inherited_

<p>Returns whether this Set contains all the elements of <code>other</code>.</p>

## Implementation

```dart
bool containsAll(Iterable<Object?> other) {
  for (var o in other) {
    if (!contains(o)) return false;
  }
  return true;
}
```


