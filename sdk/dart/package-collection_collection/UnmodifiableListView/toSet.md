
# toSet method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L267)
    *<Null safety>*


Set&lt;E> toSet
()
_inherited_

<p>Creates a <code>Set</code> containing the same elements as this iterable.</p>
<p>The set may contain fewer elements than the iterable,
if the iterable contains an element more than once,
or it contains one or more elements that are equal.
The order of the elements in the set is not guaranteed to be the same
as for the iterable.</p>

## Implementation

```dart
Set<E> toSet() {
  Set<E> result = Set<E>();
  for (int i = 0; i < length; i++) {
    result.add(this[i]);
  }
  return result;
}
```


