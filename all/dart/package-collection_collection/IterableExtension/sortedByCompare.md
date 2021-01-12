
# sortedByCompare&lt;K> method

    *<Null safety>*


List&lt;T> sortedByCompare
&lt;K>(K keyOf(T element), Comparator&lt;K> compare)


<p>Creates a sorted list of the elements of the iterable.</p>
<p>The elements are ordered by the <code>compare</code> <code>Comparator</code> of the
property <code>keyOf</code> of the element.</p>

## Implementation

```dart
List<T> sortedByCompare<K>(
    K Function(T element) keyOf, Comparator<K> compare) {
  var elements = [...this];
  quickSortBy<T, K>(elements, keyOf, compare);
  return elements;
}
```


