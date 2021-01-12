
# CombinedMapView&lt;K, V> constructor

    *<Null safety>*



CombinedMapView&lt;K, V>(Iterable&lt;Map&lt;K, V>> _maps)

<p>Create a new combined view of multiple maps.</p>
<p>The iterable is accessed lazily so it should be collection type like
<code>List</code> or <code>Set</code> rather than a lazy iterable produced by <code>map()</code> et al.</p>

## Implementation

```dart
CombinedMapView(this._maps);
```


