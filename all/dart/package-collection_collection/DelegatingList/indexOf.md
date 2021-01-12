
# indexOf method

    *<Null safety>*

- @override

int indexOf
(E element, [int start = 0])
_override_

<p>Returns the first index of <code>element</code> in this list.</p>
<p>Searches the list from index <code>start</code> to the end of the list.
The first time an object <code>o</code> is encountered so that <code>o == element</code>,
the index of <code>o</code> is returned.</p>
<pre class="language-dart"><code>List&lt;String&gt; notes = ['do', 're', 'mi', 're'];
notes.indexOf('re');    // 1
notes.indexOf('re', 2); // 3
</code></pre>
<p>Returns -1 if <code>element</code> is not found.</p>
<pre class="language-dart"><code>notes.indexOf('fa');    // -1
</code></pre>

## Implementation

```dart
@override
int indexOf(E element, [int start = 0]) => _base.indexOf(element, start);
```


