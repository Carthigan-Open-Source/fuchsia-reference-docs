
# add method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L276)
    *<Null safety>*


void add
(T element)
_inherited_

<p>Adds <code>value</code> to the end of this list,
extending the length by one.</p>
<p>Throws an <code>UnsupportedError</code> if the list is fixed-length.</p>

## Implementation

```dart
void add(E element) {
  // This implementation only works for lists which allow `null` as element.
  this[this.length++] = element;
}
```


