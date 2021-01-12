
# insert method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L525)
    *<Null safety>*


void insert
(int index, T element)
_inherited_

<p>Inserts the object at position <code>index</code> in this list.</p>
<p>This increases the length of the list by one and shifts all objects
at or after the index towards the end of the list.</p>
<p>The list must be growable.
The <code>index</code> value must be non-negative and no greater than <a href="../../package-collection_collection/CombinedListView/length.md">length</a>.</p>

## Implementation

```dart
void insert(int index, E element) {
  ArgumentError.checkNotNull(index, "index");
  var length = this.length;
  RangeError.checkValueInInterval(index, 0, length, "index");
  add(element);
  if (index != length) {
    setRange(index + 1, length + 1, this, index);
    this[index] = element;
  }
}
```


