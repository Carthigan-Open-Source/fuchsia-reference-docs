
# difference method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L109)
    *<Null safety>*


Set&lt;E> difference
(Set&lt;Object?> other)
_inherited_

<p>Returns a new set with the elements of this that are not in <code>other</code>.</p>
<p>That is, the returned set contains all the elements of this <code>Set</code> that
are not elements of <code>other</code> according to <code>other.contains</code>.</p>

## Implementation

```dart
Set<E> difference(Set<Object?> other) {
  Set<E> result = toSet();
  for (E element in this) {
    if (other.contains(element)) result.remove(element);
  }
  return result;
}
```


