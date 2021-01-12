
# isSortedBy&lt;K extends Comparable&lt;K>> method

    *<Null safety>*


bool isSortedBy
&lt;K extends Comparable&lt;K>>(K keyOf(T element))


<p>Whether the elements are sorted by their <code>keyOf</code> property.</p>
<p>Applies <code>keyOf</code> to each element in iteration order,
then checks whether the results are in non-decreasing <code>Comparable</code> order.</p>

## Implementation

```dart
bool isSortedBy<K extends Comparable<K>>(K Function(T element) keyOf) {
  var iterator = this.iterator;
  if (!iterator.moveNext()) return true;
  var previousKey = keyOf(iterator.current);
  while (iterator.moveNext()) {
    var key = keyOf(iterator.current);
    if (previousKey.compareTo(key) > 0) return false;
    previousKey = key;
  }
  return true;
}
```


