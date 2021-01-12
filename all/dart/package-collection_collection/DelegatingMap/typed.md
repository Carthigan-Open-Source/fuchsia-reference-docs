
# typed&lt;K, V> method

    *<Null safety>*

- @Deprecated(&#39;Use map.cast&lt;K, V&gt; instead.&#39;)

Map&lt;K, V> ~~typed~~
&lt;K, V>(Map base)
_@Deprecated(&#39;Use map.cast&lt;K, V&gt; instead.&#39;)_

<p>Creates a wrapper that asserts the types of keys and values in <code>base</code>.</p>
<p>This soundly converts a <code>Map</code> without generic types to a <code>Map&lt;K, V&gt;</code> by
asserting that its keys are instances of <code>E</code> and its values are instances
of <code>V</code> whenever they're accessed. If they're not, it throws a <code>CastError</code>.
Note that even if an operation throws a <code>CastError</code>, it may still mutate
the underlying collection.</p>
<p>This forwards all operations to <code>base</code>, so any changes in <code>base</code> will be
reflected in <a href="../../package-collection_collection/DelegatingMap-class.md">this</a>. If <code>base</code> is already a <code>Map&lt;K, V&gt;</code>, it's returned
unmodified.</p>

## Implementation

```dart
@Deprecated('Use map.cast<K, V> instead.')
static Map<K, V> typed<K, V>(Map base) => base.cast<K, V>();
```


