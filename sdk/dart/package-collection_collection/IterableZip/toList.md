
# toList method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L403)
    *<Null safety>*


List&lt;List&lt;T>> toList
({bool growable: true})
_inherited_

<p>Creates a <code>List</code> containing the elements of this <code>Iterable</code>.</p>
<p>The elements are in iteration order.
The list is fixed-length if <code>growable</code> is false.</p>

## Implementation

```dart
List<E> toList({bool growable = true}) {
  return List<E>.of(this, growable: growable);
}
```


