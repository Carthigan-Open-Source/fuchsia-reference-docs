
# lowerBound&lt;E> function

    *<Null safety>*


int lowerBound
&lt;E>(List&lt;E> sortedList, E value, {int compare(E, E)})

<p>Returns the first position in <code>sortedList</code> that does not compare less than
<code>value</code>.</p>
<p>If the list isn't sorted according to the <code>compare</code> function, the result
is unpredictable.</p>
<p>If <code>compare</code> is omitted, this defaults to calling <code>Comparable.compareTo</code> on
the objects. In this case, the objects must be <code>Comparable</code>.</p>
<p>Returns <code>sortedList.length</code> if all the items in <code>sortedList</code> compare less
than <code>value</code>.</p>

## Implementation

```dart
int lowerBound<E>(List<E> sortedList, E value, {int Function(E, E)? compare}) {
  compare ??= defaultCompare;
  return lowerBoundBy<E, E>(sortedList, identity, compare, value);
}
```


