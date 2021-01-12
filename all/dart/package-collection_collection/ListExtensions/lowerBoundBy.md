
# lowerBoundBy&lt;K extends Comparable&lt;K>> method

    *<Null safety>*


int lowerBoundBy
&lt;K extends Comparable&lt;K>>(E element, K keyOf(E), [int start = 0, int? end])


<p>Returns the index where <code>element</code> should be in this sorted list.</p>
<p>Uses binary search to find the location of <code>element</code>.
The list <em>must</em> be sorted according to the
natural ordering of the <code>keyOf</code> of the elements,
otherwise the result is unspecified.</p>
<p>If <code>element</code> is in the list, its index is returned,
otherwise returns the first position where adding <code>element</code>
would keep the list sorted. This may be the <code>length</code> of
the list if all elements of the list compare less than
<code>element</code>.</p>
<p>If <code>start</code> and <code>end</code> are supplied, only that range is searched,
and only that range need to be sorted.</p>

## Implementation

```dart
int lowerBoundBy<K extends Comparable<K>>(E element, K Function(E) keyOf,
        [int start = 0, int? end]) =>
    algorithms.lowerBoundBy<E, K>(
        this, keyOf, compareComparable, element, start, end);
```


