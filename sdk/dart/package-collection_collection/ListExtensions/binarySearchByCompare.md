
# binarySearchByCompare&lt;K> method

    *<Null safety>*


int binarySearchByCompare
&lt;K>(E element, K keyOf(E element), int compare(K, K), [int start = 0, int? end])


<p>Returns the index of <code>element</code> in this sorted list.</p>
<p>Uses binary search to find the location of <code>element</code>.
The list <em>must</em> be sorted according to <code>compare</code> on the <code>keyOf</code> of elements,
otherwise the result is unspecified.</p>
<p>Returns -1 if <code>element</code> does not occur in this list.</p>
<p>If <code>start</code> and <code>end</code> are supplied, only the list range from <code>start</code> to <code>end</code>
is searched, and only that range needs to be sorted.</p>

## Implementation

```dart
int binarySearchByCompare<K>(
        E element, K Function(E element) keyOf, int Function(K, K) compare,
        [int start = 0, int? end]) =>
    algorithms.binarySearchBy<E, K>(
        this, keyOf, compare, element, start, end);
```


