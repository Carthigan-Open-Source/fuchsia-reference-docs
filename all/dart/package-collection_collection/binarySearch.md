
# binarySearch&lt;E> function

    *<Null safety>*


int binarySearch
&lt;E>(List&lt;E> sortedList, E value, {int compare(E, E)})

<p>Returns a position of the <code>value</code> in <code>sortedList</code>, if it is there.</p>
<p>If the list isn't sorted according to the <code>compare</code> function, the result
is unpredictable.</p>
<p>If <code>compare</code> is omitted, this defaults to calling <code>Comparable.compareTo</code> on
the objects. In this case, the objects must be <code>Comparable</code>.</p>
<p>Returns -1 if <code>value</code> is not in the list.</p>

## Implementation

```dart
int binarySearch<E>(List<E> sortedList, E value,
    {int Function(E, E)? compare}) {
  compare ??= defaultCompare;
  return binarySearchBy<E, E>(sortedList, identity, compare, value);
}
```


