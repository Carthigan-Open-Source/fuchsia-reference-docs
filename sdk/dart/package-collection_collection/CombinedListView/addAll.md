
# addAll method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L281)
    *<Null safety>*


void addAll
(Iterable&lt;T> iterable)
_inherited_

<p>Appends all objects of <code>iterable</code> to the end of this list.</p>
<p>Extends the length of the list by the number of objects in <code>iterable</code>.
Throws an <code>UnsupportedError</code> if this list is fixed-length.</p>

## Implementation

```dart
void addAll(Iterable<E> iterable) {
  int i = this.length;
  for (E element in iterable) {
    assert(this.length == i || (throw ConcurrentModificationError(this)));
    add(element);
    i++;
  }
}
```


