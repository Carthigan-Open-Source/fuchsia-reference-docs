
# containsValue method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L133)
    *<Null safety>*


bool containsValue
(Object? value)
_inherited_

<p>Returns true if this map contains the given <code>value</code>.</p>
<p>Returns true if any of the values in the map are equal to <code>value</code>
according to the <code>==</code> operator.</p>

## Implementation

```dart
bool containsValue(Object? value) {
  for (K key in keys) {
    if (this[key] == value) return true;
  }
  return false;
}
```


