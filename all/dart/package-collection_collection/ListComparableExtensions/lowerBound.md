
# lowerBound method

    *<Null safety>*


int lowerBound
(E element, [int compare(E, E)])


<p>Returns the index where <code>element</code> should be in this sorted list.</p>
<p>Uses binary search to find the location of where <code>element</code> should be.
The list <em>must</em> be sorted according to <code>compare</code>,
otherwise the result is unspecified.
If <code>compare</code> is omitted, it uses the natural order of the elements.</p>
<p>If <code>element</code> does not occur in this list, the returned index is
the first index where inserting <code>element</code> would keep the list
sorted.</p>

## Implementation

```dart
int lowerBound(E element, [int Function(E, E)? compare]) =>
    algorithms.lowerBoundBy<E, E>(
        this, identity, compare ?? compareComparable, element);
```


