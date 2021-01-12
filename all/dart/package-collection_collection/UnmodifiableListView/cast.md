
# cast&lt;R> method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/collections.dart#L20)
    *<Null safety>*


List&lt;R> cast
&lt;R>()
_override_

<p>Returns a view of this list as a list of <code>R</code> instances.</p>
<p>If this list contains only instances of <code>R</code>, all read operations
will work correctly. If any operation tries to access an element
that is not an instance of <code>R</code>, the access will throw instead.</p>
<p>Elements added to the list (e.g., by using <a href="../../package-collection_collection/UnmodifiableListView/add.md">add</a> or <a href="../../package-collection_collection/UnmodifiableListView/addAll.md">addAll</a>)
must be instance of <code>R</code> to be valid arguments to the adding function,
and they must be instances of <code>E</code> as well to be accepted by
this list as well.</p>
<p>Typically implemented as <code>List.castFrom&lt;E, R&gt;(this)</code>.</p>

## Implementation

```dart
List<R> cast<R>() => UnmodifiableListView(_source.cast<R>());
```


