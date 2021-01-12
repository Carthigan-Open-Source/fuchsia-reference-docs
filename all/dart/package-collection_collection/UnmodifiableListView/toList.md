
# toList method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L257)
    *<Null safety>*


List&lt;E> toList
({bool growable: true})
_inherited_

<p>Creates a <code>List</code> containing the elements of this <code>Iterable</code>.</p>
<p>The elements are in iteration order.
The list is fixed-length if <code>growable</code> is false.</p>

## Implementation

```dart
List<E> toList({bool growable = true}) {
  if (this.isEmpty) return List<E>.empty(growable: growable);
  var first = this[0];
  var result = List<E>.filled(this.length, first, growable: growable);
  for (int i = 1; i < this.length; i++) {
    result[i] = this[i];
  }
  return result;
}
```


