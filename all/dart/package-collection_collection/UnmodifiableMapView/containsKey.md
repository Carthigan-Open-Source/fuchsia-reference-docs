
# containsKey method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L342)
    *<Null safety>*


bool containsKey
(Object? key)
_inherited_

<p>Returns true if this map contains the given <code>key</code>.</p>
<p>Returns true if any of the keys in the map are equal to <code>key</code>
according to the equality used by the map.</p>

## Implementation

```dart
bool containsKey(Object? key) => _map.containsKey(key);
```


