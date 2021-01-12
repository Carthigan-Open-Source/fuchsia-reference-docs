
# update method

    *<Null safety>*

- @override

V update
(K key, V update(V), {V ifAbsent()})
_override_

<p>Updates the value for the provided <code>key</code>.</p>
<p>Returns the new value of the key.</p>
<p>If the key is present, invokes <code>update</code> with the current value and stores
the new value in the map.</p>
<p>If the key is not present and <code>ifAbsent</code> is provided, calls <code>ifAbsent</code>
and adds the key with the returned value to the map.</p>
<p>It's an error if the key is not present and <code>ifAbsent</code> is not provided.</p>

## Implementation

```dart
@override
V update(K key, V Function(V) update, {V Function()? ifAbsent}) =>
    _base.update(_canonicalize(key), (pair) {
      var value = pair.value;
      var newValue = update(value);
      if (identical(newValue, value)) return pair;
      return MapEntry(key, newValue);
    },
        ifAbsent:
            ifAbsent == null ? null : () => MapEntry(key, ifAbsent())).value;
```


