
# maxBy&lt;S, T> function

    *<Null safety>*


S? maxBy
&lt;S, T>(Iterable&lt;S> values, T orderBy(S?), {int? compare(T, T)})

<p>Returns the element of <code>values</code> for which <code>orderBy</code> returns the maximum
value.</p>
<p>The values returned by <code>orderBy</code> are compared using the <code>compare</code> function.
If <code>compare</code> is omitted, values must implement <code>Comparable&lt;T&gt;</code> and they are
compared using their <code>Comparable.compareTo</code>.</p>
<p>Returns <code>null</code> if <code>values</code> is empty.</p>

## Implementation

```dart
S? maxBy<S, T>(Iterable<S> values, T Function(S?) orderBy,
    {int? Function(T, T)? compare}) {
  compare ??= defaultCompare;

  S? maxValue;
  T? maxOrderBy;
  for (var element in values) {
    var elementOrderBy = orderBy(element);
    if (maxOrderBy == null || compare(elementOrderBy, maxOrderBy)! > 0) {
      maxValue = element;
      maxOrderBy = elementOrderBy;
    }
  }
  return maxValue;
}
```


