
# isSorted method

    *<Null safety>*


bool isSorted
(Comparator&lt;T> compare)


<p>Whether the elements are sorted by the <code>compare</code> ordering.</p>
<p>Compares pairs of elements using <code>compare</code> to check that
the elements of this iterable to check
that earlier elements always compare
smaller than or equal to later elements.</p>
<p>An single-element or empty iterable is trivially in sorted order.</p>

## Implementation

```dart
bool isSorted(Comparator<T> compare) {
  var iterator = this.iterator;
  if (!iterator.moveNext()) return true;
  var previousElement = iterator.current;
  while (iterator.moveNext()) {
    var element = iterator.current;
    if (compare(previousElement, element) > 0) return false;
    previousElement = element;
  }
  return true;
}
```


