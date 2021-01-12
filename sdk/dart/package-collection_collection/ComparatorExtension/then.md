
# then method

    *<Null safety>*


Comparator&lt;T> then
(Comparator&lt;T> tieBreaker)


<p>Combine comparators sequentially.</p>
<p>Creates a comparator which orders elements the same way as
this comparator, except that when two elements are considered
equal, the <code>tieBreaker</code> comparator is used instead.</p>

## Implementation

```dart
Comparator<T> then(Comparator<T> tieBreaker) => (T a, T b) {
      var result = this(a, b);
      if (result == 0) result = tieBreaker(a, b);
      return result;
    };
```


