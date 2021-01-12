
# fold&lt;T> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L233)
    *<Null safety>*


T fold
&lt;T>(T initialValue, T combine(T previousValue, E element))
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
T fold<T>(T initialValue, T combine(T previousValue, E element)) {
  var value = initialValue;
  int length = this.length;
  for (int i = 0; i < length; i++) {
    value = combine(value, this[i]);
    if (length != this.length) {
      throw ConcurrentModificationError(this);
    }
  }
  return value;
}
```


