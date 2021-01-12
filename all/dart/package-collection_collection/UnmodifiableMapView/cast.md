
# cast&lt;RK, RV> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/maps.dart#L386)
    *<Null safety>*


Map&lt;RK, RV> cast
&lt;RK, RV>()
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
Map<RK, RV> cast<RK, RV>() =>
    UnmodifiableMapView<RK, RV>(_map.cast<RK, RV>());
```


