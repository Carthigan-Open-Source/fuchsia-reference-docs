
# sorted method

    *<Null safety>*


List&lt;T> sorted
(Comparator&lt;T> compare)


<p>Creates a sorted list of the elements of the iterable.</p>
<p>The elements are ordered by the <code>compare</code> <code>Comparator</code>.</p>

## Implementation

```dart
List<T> sorted(Comparator<T> compare) => [...this]..sort(compare);
```


