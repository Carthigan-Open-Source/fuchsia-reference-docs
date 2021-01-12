
# sortBy&lt;K extends Comparable&lt;K>> method

    *<Null safety>*


void sortBy
&lt;K extends Comparable&lt;K>>(K keyOf(E element), [int start = 0, int? end])


<p>Sorts elements by the natural order of their <code>keyOf</code> property.</p>
<p>Sorts elements from <code>start</code> to <code>end</code>, defaulting to the entire list.</p>

## Implementation

```dart
void sortBy<K extends Comparable<K>>(K Function(E element) keyOf,
    [int start = 0, int? end]) {
  quickSortBy<E, K>(this, keyOf, compareComparable, start, end);
}
```


