
# union method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L97)
    *<Null safety>*


Set&lt;E> union
(Set&lt;E> other)
_inherited_

<p>Returns a new set which contains all the elements of this set and <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> and
all the elements of <code>other</code>.</p>

## Implementation

```dart
Set<E> union(Set<E> other) {
  return toSet()..addAll(other);
}
```


