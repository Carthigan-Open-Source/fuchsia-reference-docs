
# length property

    *<Null safety>*


int length
  
_override_

<p>Returns the number of elements in <a href="../../package-collection_collection/CombinedIterableView-class.md">this</a>.</p>
<p>Counting all elements may involve iterating through all elements and can
therefore be slow.
Some iterables have a more efficient way to find the number of elements.</p>

## Implementation

```dart
@override
int get length => _iterables.fold(0, (length, i) => length + i.length);
```


