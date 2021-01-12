
# cast&lt;R> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L46)
    *<Null safety>*


Set&lt;R> cast
&lt;R>()
_inherited_

<p>Provides a view of this set as a set of <code>R</code> instances.</p>
<p>If this set contains only instances of <code>R</code>, all read operations
will work correctly. If any operation tries to access an element
that is not an instance of <code>R</code>, the access will throw instead.</p>
<p>Elements added to the set (e.g., by using <a href="../../package-collection_collection/UnmodifiableSetMixin/add.md">add</a> or <a href="../../package-collection_collection/UnmodifiableSetMixin/addAll.md">addAll</a>)
must be instance of <code>R</code> to be valid arguments to the adding function,
and they must be instances of <code>E</code> as well to be accepted by
this set as well.</p>

## Implementation

```dart
Set<R> cast<R>() => Set.castFrom<E, R>(this);
```


