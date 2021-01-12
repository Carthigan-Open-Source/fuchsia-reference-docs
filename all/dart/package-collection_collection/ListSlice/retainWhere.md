
# retainWhere method

    *<Null safety>*

- @override

void retainWhere
(bool test(E element))
_override_

<p>Removes all objects from this list that fail to satisfy <code>test</code>.</p>
<p>An object <code>o</code> satisfies <code>test</code> if <code>test(o)</code> is true.</p>
<pre class="language-dart"><code>List&lt;String&gt; numbers = ['one', 'two', 'three', 'four'];
numbers.retainWhere((item) =&gt; item.length == 3);
numbers.join(', '); // 'one, two'
</code></pre>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list.</p>

## Implementation

```dart
@override
void retainWhere(bool Function(E element) test) {
  throw UnsupportedError('Cannot remove from a fixed-length list');
}
```


