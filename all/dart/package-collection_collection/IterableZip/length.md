
# length property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L425)
    *<Null safety>*


int length
  
_inherited_

<p>Returns the number of elements in <a href="../../package-collection_collection/IterableZip-class.md">this</a>.</p>
<p>Counting all elements may involve iterating through all elements and can
therefore be slow.
Some iterables have a more efficient way to find the number of elements.</p>

## Implementation

```dart
int get length {
  assert(this is! EfficientLengthIterable);
  int count = 0;
  Iterator it = iterator;
  while (it.moveNext()) {
    count++;
  }
  return count;
}
```


