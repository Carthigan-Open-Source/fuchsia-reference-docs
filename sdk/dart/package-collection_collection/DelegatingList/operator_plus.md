
# operator + method

    *<Null safety>*

- @override

List&lt;E> operator +
(List&lt;E> other)
_override_

<p>Returns the concatenation of this list and <code>other</code>.</p>
<p>Returns a new list containing the elements of this list followed by
the elements of <code>other</code>.</p>
<p>The default behavior is to return a normal growable list.
Some list types may choose to return a list of the same type as themselves
(see <code>Uint8List.+</code>);</p>

## Implementation

```dart
@override
List<E> operator +(List<E> other) => _base + other;
```


