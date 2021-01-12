
# reduce method

    *<Null safety>*

- @override

E reduce
(E combine(E value, E element))
_inherited_

<p>Reduces a collection to a single value by iteratively combining elements
of the collection using the provided function.</p>
<p>The iterable must have at least one element.
If it has only one element, that element is returned.</p>
<p>Otherwise this method starts with the first element from the iterator,
and then combines it with the remaining elements in iteration order,
as if by:</p>
<pre class="language-dart"><code>E value = iterable.first;
iterable.skip(1).forEach((element) {
  value = combine(value, element);
});
return value;
</code></pre>
<p>Example of calculating the sum of an iterable:</p>
<pre class="language-dart"><code>iterable.reduce((value, element) =&gt; value + element);
</code></pre>

## Implementation

```dart
@override
E reduce(E Function(E value, E element) combine) => _base.reduce(combine);
```


