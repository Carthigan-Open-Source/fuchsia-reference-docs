
# equals method

    *<Null safety>*


bool equals
(List&lt;E> other, [[Equality](../../package-collection_collection/Equality-class.md)&lt;E> equality = const DefaultEquality()])


<p>Whether <code>other</code> has the same elements as this list.</p>
<p>Returns true iff <code>other</code> has the same <code>length</code>
as this list, and the elemets of this list and <code>other</code>
at the same indices are equal according to <code>equality</code>,
which defaults to using <code>==</code>.</p>

## Implementation

```dart
bool equals(List<E> other, [Equality<E> equality = const DefaultEquality()]) {
  if (length != other.length) return false;
  for (var i = 0; i < length; i++) {
    if (!equality.equals(this[i], other[i])) return false;
  }
  return true;
}
```


