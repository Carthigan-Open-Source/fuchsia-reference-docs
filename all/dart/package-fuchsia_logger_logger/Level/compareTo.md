
# compareTo method

    *<Null safety>*

- @override

int compareTo
([Level](../../package-fuchsia_logger_logger/Level-class.md) other)
_override_

<p>Compares this object to another <code>Comparable</code></p>
<p>Returns a value like a <code>Comparator</code> when comparing <code>this</code> to <code>other</code>.
That is, it returns a negative integer if <code>this</code> is ordered before <code>other</code>,
a positive integer if <code>this</code> is ordered after <code>other</code>,
and zero if <code>this</code> and <code>other</code> are ordered together.</p>
<p>The <code>other</code> argument must be a value that is comparable to this object.</p>

## Implementation

```dart
@override
int compareTo(Level other) => value - other.value;
```


