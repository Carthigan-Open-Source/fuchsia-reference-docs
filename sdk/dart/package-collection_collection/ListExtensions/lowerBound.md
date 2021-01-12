
# lowerBound method

    *<Null safety>*


int lowerBound
(E element, int compare(E, E))


<p>Returns the index where <code>element</code> should be in this sorted list.</p>
<p>Uses binary search to find the location of <code>element</code>.
The list <em>must</em> be sorted according to <code>compare</code>,
otherwise the result is unspecified.</p>
<p>If <code>element</code> is in the list, its index is returned,
otherwise returns the first position where adding <code>element</code>
would keep the list sorted. This may be the <code>length</code> of
the list if all elements of the list compare less than
<code>element</code>.</p>

## Implementation

```dart
int lowerBound(E element, int Function(E, E) compare) =>
    algorithms.lowerBoundBy<E, E>(this, identity, compare, element);
```


