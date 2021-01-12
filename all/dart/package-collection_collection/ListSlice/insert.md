
# insert method

    *<Null safety>*

- @override

void insert
(int index, E element)
_override_

<p>Inserts the object at position <code>index</code> in this list.</p>
<p>This increases the length of the list by one and shifts all objects
at or after the index towards the end of the list.</p>
<p>The list must be growable.
The <code>index</code> value must be non-negative and no greater than <a href="../../package-collection_collection/ListSlice/length.md">length</a>.</p>

## Implementation

```dart
@override
void insert(int index, E element) {
  throw UnsupportedError('Cannot add to a fixed-length list');
}
```


