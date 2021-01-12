
# typed&lt;E> method

    *<Null safety>*

- @Deprecated(&#39;Use queue.cast&lt;E&gt; instead.&#39;)

Queue&lt;E> ~~typed~~
&lt;E>(Queue base)
_@Deprecated(&#39;Use queue.cast&lt;E&gt; instead.&#39;)_

<p>Creates a wrapper that asserts the types of values in <code>base</code>.</p>
<p>This soundly converts a <code>Queue</code> without a generic type to a <code>Queue&lt;E&gt;</code> by
asserting that its elements are instances of <code>E</code> whenever they're
accessed. If they're not, it throws a <code>CastError</code>. Note that even if an
operation throws a <code>CastError</code>, it may still mutate the underlying
collection.</p>
<p>This forwards all operations to <code>base</code>, so any changes in <code>base</code> will be
reflected in <a href="../../package-collection_collection/DelegatingQueue-class.md">this</a>. If <code>base</code> is already a <code>Queue&lt;E&gt;</code>, it's returned
unmodified.</p>

## Implementation

```dart
@Deprecated('Use queue.cast<E> instead.')
static Queue<E> typed<E>(Queue base) => base.cast<E>();
```


