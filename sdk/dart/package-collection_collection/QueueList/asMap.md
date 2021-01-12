
# asMap method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L376)
    *<Null safety>*


Map&lt;int, E> asMap
()
_inherited_

<p>Returns an unmodifiable <code>Map</code> view of <code>this</code>.</p>
<p>The map uses the indices of this list as keys and the corresponding objects
as values. The <code>Map.keys</code> <code>Iterable</code> iterates the indices of this list
in numerical order.</p>
<pre class="language-dart"><code>List&lt;String&gt; words = ['fee', 'fi', 'fo', 'fum'];
Map&lt;int, String&gt; map = words.asMap();
map[0] + map[1];   // 'feefi';
map.keys.toList(); // [0, 1, 2, 3]
</code></pre>

## Implementation

```dart
Map<int, E> asMap() {
  return ListMapView<E>(this);
}
```


