
# remove method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L290)
    *<Null safety>*


bool remove
(Object? element)
_inherited_

<p>Removes the first occurrence of <code>value</code> from this list.</p>
<p>Returns true if <code>value</code> was in the list, false otherwise.</p>
<pre class="language-dart"><code>List&lt;String&gt; parts = ['head', 'shoulders', 'knees', 'toes'];
parts.remove('head'); // true
parts.join(', ');     // 'shoulders, knees, toes'
</code></pre>
<p>The method has no effect if <code>value</code> was not in the list.</p>
<pre class="language-dart"><code>// Note: 'head' has already been removed.
parts.remove('head'); // false
parts.join(', ');     // 'shoulders, knees, toes'
</code></pre>
<p>An <code>UnsupportedError</code> occurs if the list is fixed-length.</p>

## Implementation

```dart
bool remove(Object? element) {
  for (int i = 0; i < this.length; i++) {
    if (this[i] == element) {
      this._closeGap(i, i + 1);
      return true;
    }
  }
  return false;
}
```


