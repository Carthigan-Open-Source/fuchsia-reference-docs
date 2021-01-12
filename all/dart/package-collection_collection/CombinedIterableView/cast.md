
# cast&lt;R> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L170)
    *<Null safety>*


Iterable&lt;R> cast
&lt;R>()
_inherited_

<p>Provides a view of this iterable as an iterable of <code>R</code> instances.</p>
<p>If this iterable only contains instances of <code>R</code>, all operations
will work correctly. If any operation tries to access an element
that is not an instance of <code>R</code>, the access will throw instead.</p>
<p>When the returned iterable creates a new object that depends on
the type <code>R</code>, e.g., from <a href="../../package-collection_collection/CombinedIterableView/toList.md">toList</a>, it will have exactly the type <code>R</code>.</p>

## Implementation

```dart
Iterable<R> cast<R>() => Iterable.castFrom<E, R>(this);
```


