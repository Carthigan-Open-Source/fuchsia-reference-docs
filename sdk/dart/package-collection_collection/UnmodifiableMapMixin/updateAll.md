
# updateAll method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/map.dart#L281)
    *<Null safety>*


void updateAll
(V update(K key, V value))
_inherited_

<p>Updates all values.</p>
<p>Iterates over all entries in the map and updates them with the result
of invoking <code>update</code>.</p>

## Implementation

```dart
void updateAll(V update(K key, V value));
```


