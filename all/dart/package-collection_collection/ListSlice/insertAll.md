
# insertAll method

    *<Null safety>*

- @override

void insertAll
(int index, Iterable&lt;E> iterable)
_override_

<p>Inserts all objects of <code>iterable</code> at position <code>index</code> in this list.</p>
<p>This increases the length of the list by the length of <code>iterable</code> and
shifts all later objects towards the end of the list.</p>
<p>The list must be growable.
The <code>index</code> value must be non-negative and no greater than <a href="../../package-collection_collection/ListSlice/length.md">length</a>.</p>

## Implementation

```dart
@override
void insertAll(int index, Iterable<E> iterable) {
  throw UnsupportedError('Cannot add to a fixed-length list');
}
```


