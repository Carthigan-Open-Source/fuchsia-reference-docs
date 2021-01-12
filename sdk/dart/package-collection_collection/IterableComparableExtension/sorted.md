
# sorted method

    *<Null safety>*


List&lt;T> sorted
([Comparator&lt;T>? compare])


<p>Creates a sorted list of the elements of the iterable.</p>
<p>If the <code>compare</code> function is not supplied, the sorting uses the
natural <code>Comparable</code> ordering of the elements.</p>

## Implementation

```dart
List<T> sorted([Comparator<T>? compare]) => [...this]..sort(compare);
```


