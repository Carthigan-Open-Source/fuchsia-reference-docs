
# UnmodifiableListView&lt;E> constructor

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/collections.dart#L18)
    *<Null safety>*



UnmodifiableListView&lt;E>(Iterable&lt;E> source)

<p>Creates an unmodifiable list backed by <code>source</code>.</p>
<p>The <code>source</code> of the elements may be a <code>List</code> or any <code>Iterable</code> with
efficient <code>Iterable.length</code> and <code>Iterable.elementAt</code>.</p>

## Implementation

```dart
UnmodifiableListView(Iterable<E> source) : _source = source;
```


