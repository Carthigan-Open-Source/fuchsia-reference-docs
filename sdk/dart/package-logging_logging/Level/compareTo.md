
# compareTo method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) compareTo
([Level](../../package-logging_logging/Level-class.md) other)
_override_

<p>Compares this object to another <a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Comparable-class.html">Comparable</a></p>
<p>Returns a value like a <a href="https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/Comparator.html">Comparator</a> when comparing <code>this</code> to <code>other</code>.
That is, it returns a negative integer if <code>this</code> is ordered before <code>other</code>,
a positive integer if <code>this</code> is ordered after <code>other</code>,
and zero if <code>this</code> and <code>other</code> are ordered together.</p>
<p>The <code>other</code> argument must be a value that is comparable to this object.</p>

## Implementation

```dart
@override
int compareTo(Level other) => value - other.value;
```


