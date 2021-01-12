
# isSortedByCompare&lt;K> method

    *<Null safety>*


bool isSortedByCompare
&lt;K>(K keyOf(T element), Comparator&lt;K> compare)


<p>Whether the elements are <code>compare</code>-sorted by their <code>keyOf</code> property.</p>
<p>Applies <code>keyOf</code> to each element in iteration order,
then checks whether the results are in non-decreasing order
using the <code>compare</code> <code>Comparator</code>..</p>

## Implementation

```dart
bool isSortedByCompare<K>(
    K Function(T element) keyOf, Comparator<K> compare) {
  var iterator = this.iterator;
  if (!iterator.moveNext()) return true;
  var previousKey = keyOf(iterator.current);
  while (iterator.moveNext()) {
    var key = keyOf(iterator.current);
    if (compare(previousKey, key) > 0) return false;
    previousKey = key;
  }
  return true;
}
```


