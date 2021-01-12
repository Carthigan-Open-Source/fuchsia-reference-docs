
# update method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/map.dart#L273)
    *<Null safety>*


V update
(K key, V update(V value), {V ifAbsent()})
_inherited_

<p>Updates the value for the provided <code>key</code>.</p>
<p>Returns the new value of the key.</p>
<p>If the key is present, invokes <code>update</code> with the current value and stores
the new value in the map.</p>
<p>If the key is not present and <code>ifAbsent</code> is provided, calls <code>ifAbsent</code>
and adds the key with the returned value to the map.</p>
<p>It's an error if the key is not present and <code>ifAbsent</code> is not provided.</p>

## Implementation

```dart
V update(K key, V update(V value), {V ifAbsent()?});
```


