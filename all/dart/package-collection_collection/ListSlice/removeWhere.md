
# removeWhere method

    *<Null safety>*

- @override

void removeWhere
(bool test(E element))
_override_

<p>Removes all objects from this list that satisfy <code>test</code>.</p>
<p>An object <code>o</code> satisfies <code>test</code> if <code>test(o)</code> is true.</p>
<pre class="language-dart"><code>List&lt;String&gt; numbers = ['one', 'two', 'three', 'four'];
numbers.removeWhere((item) =&gt; item.length == 3);
numbers.join(', '); // 'three, four'
</code></pre>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list.</p>

## Implementation

```dart
@override
void removeWhere(bool Function(E element) test) {
  throw UnsupportedError('Cannot remove from a fixed-length list');
}
```


