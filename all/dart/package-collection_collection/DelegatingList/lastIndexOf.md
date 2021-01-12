
# lastIndexOf method

    *<Null safety>*

- @override

int lastIndexOf
(E element, [int? start])
_override_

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
@override
int lastIndexOf(E element, [int? start]) => _base.lastIndexOf(element, start);
```


