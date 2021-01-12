
# compareBy&lt;R> method

    *<Null safety>*


Comparator&lt;R> compareBy
&lt;R>(T keyOf(R))


<p>Makes a comparator on <code>R</code> values using this comparator.</p>
<p>Compares <code>R</code> values by comparing their <code>keyOf</code> value
using this comparator.</p>

## Implementation

```dart
Comparator<R> compareBy<R>(T Function(R) keyOf) =>
    (R a, R b) => this(keyOf(a), keyOf(b));
```


