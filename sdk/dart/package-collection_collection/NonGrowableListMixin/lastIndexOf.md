
# lastIndexOf method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/list.dart#L476)
    *<Null safety>*


int lastIndexOf
(E element, [int? start])
_inherited_

<p>Returns the last index of <code>element</code> in this list.</p>
<p>Searches the list backwards from index <code>start</code> to 0.</p>
<p>The first time an object <code>o</code> is encountered so that <code>o == element</code>,
the index of <code>o</code> is returned.</p>
<pre class="language-dart"><code>List&lt;String&gt; notes = ['do', 're', 'mi', 're'];
notes.lastIndexOf('re', 2); // 1
</code></pre>
<p>If <code>start</code> is not provided, this method searches from the end of the
list.</p>
<pre class="language-dart"><code>notes.lastIndexOf('re');  // 3
</code></pre>
<p>Returns -1 if <code>element</code> is not found.</p>
<pre class="language-dart"><code>notes.lastIndexOf('fa');  // -1
</code></pre>

## Implementation

```dart
int lastIndexOf(E element, [int? start]);
```


