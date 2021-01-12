
# typed&lt;E> method

    *<Null safety>*

- @Deprecated(&#39;Use iterable.cast&lt;E&gt; instead.&#39;)

Iterable&lt;E> ~~typed~~
&lt;E>(Iterable base)
_@Deprecated(&#39;Use iterable.cast&lt;E&gt; instead.&#39;)_

<p>Creates a wrapper that asserts the types of values in <code>base</code>.</p>
<p>This soundly converts an <code>Iterable</code> without a generic type to an
<code>Iterable&lt;E&gt;</code> by asserting that its elements are instances of <code>E</code> whenever
they're accessed. If they're not, it throws a <code>CastError</code>.</p>
<p>This forwards all operations to <code>base</code>, so any changes in <code>base</code> will be
reflected in <a href="../../package-collection_collection/DelegatingIterable-class.md">this</a>. If <code>base</code> is already an <code>Iterable&lt;E&gt;</code>, it's returned
unmodified.</p>

## Implementation

```dart
@Deprecated('Use iterable.cast<E> instead.')
static Iterable<E> typed<E>(Iterable base) => base.cast<E>();
```


