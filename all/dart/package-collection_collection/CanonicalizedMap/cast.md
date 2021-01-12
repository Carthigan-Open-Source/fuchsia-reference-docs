
# cast&lt;K2, V2> method

    *<Null safety>*

- @override

Map&lt;K2, V2> cast
&lt;K2, V2>()
_override_

<p>Provides a view of this map as having <code>RK</code> keys and <code>RV</code> instances,
if necessary.</p>
<p>If this map is already a <code>Map&lt;RK, RV&gt;</code>, it is returned unchanged.</p>
<p>If this set contains only keys of type <code>RK</code> and values of type <code>RV</code>,
all read operations will work correctly.
If any operation exposes a non-<code>RK</code> key or non-<code>RV</code> value,
the operation will throw instead.</p>
<p>Entries added to the map must be valid for both a <code>Map&lt;K, V&gt;</code> and a
<code>Map&lt;RK, RV&gt;</code>.</p>

## Implementation

```dart
@override
Map<K2, V2> cast<K2, V2>() => _base.cast<K2, V2>();
```


