
# sortedBy&lt;K extends Comparable&lt;K>> method

    *<Null safety>*


List&lt;T> sortedBy
&lt;K extends Comparable&lt;K>>(K keyOf(T element))


<p>Creates a sorted list of the elements of the iterable.</p>
<p>The elements are ordered by the natural ordering of the
property <code>keyOf</code> of the element.</p>

## Implementation

```dart
List<T> sortedBy<K extends Comparable<K>>(K Function(T element) keyOf) {
  var elements = [...this];
  quickSortBy<T, K>(elements, keyOf, compareComparable);
  return elements;
}
```


