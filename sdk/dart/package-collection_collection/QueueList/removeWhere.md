
# removeWhere method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L314)
    *<Null safety>*


void removeWhere
(bool test(E element))
_inherited_

<p>Removes all objects from this list that satisfy <code>test</code>.</p>
<p>An object <code>o</code> satisfies <code>test</code> if <code>test(o)</code> is true.</p>
<pre class="language-dart"><code>List&lt;String&gt; numbers = ['one', 'two', 'three', 'four'];
numbers.removeWhere((item) =&gt; item.length == 3);
numbers.join(', '); // 'three, four'
</code></pre>
<p>Throws an <code>UnsupportedError</code> if this is a fixed-length list.</p>

## Implementation

```dart
void removeWhere(bool test(E element)) {
  _filter(test, false);
}
```


