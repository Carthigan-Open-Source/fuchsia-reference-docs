
# toList method

    *<Null safety>*

- @override

List&lt;V> toList
({bool growable: true})
_inherited_

<p>Creates a <code>List</code> containing the elements of this <code>Iterable</code>.</p>
<p>The elements are in iteration order.
The list is fixed-length if <code>growable</code> is false.</p>

## Implementation

```dart
@override
List<E> toList({bool growable = true}) => _base.toList(growable: growable);
```


