
# fold&lt;T> method

    *<Null safety>*

- @override

T fold
&lt;T>(T initialValue, T combine(T previousValue, V element))
_inherited_

<p>Reduces a collection to a single value by iteratively combining each
element of the collection with an existing value</p>
<p>Uses <code>initialValue</code> as the initial value,
then iterates through the elements and updates the value with
each element using the <code>combine</code> function, as if by:</p>
<pre class="language-dart"><code>var value = initialValue;
for (E element in this) {
  value = combine(value, element);
}
return value;
</code></pre>
<p>Example of calculating the sum of an iterable:</p>
<pre class="language-dart"><code>iterable.fold(0, (prev, element) =&gt; prev + element);
</code></pre>

## Implementation

```dart
@override
T fold<T>(T initialValue, T Function(T previousValue, E element) combine) =>
    _base.fold(initialValue, combine);
```


