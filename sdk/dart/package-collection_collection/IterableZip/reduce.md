
# reduce method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L308)
    *<Null safety>*


List&lt;T> reduce
(List&lt;T> combine(List&lt;T> value, List&lt;T> element))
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
E reduce(E combine(E value, E element)) {
  Iterator<E> iterator = this.iterator;
  if (!iterator.moveNext()) {
    throw IterableElementError.noElement();
  }
  E value = iterator.current;
  while (iterator.moveNext()) {
    value = combine(value, iterator.current);
  }
  return value;
}
```


