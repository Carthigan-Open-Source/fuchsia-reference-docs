
# operator + method

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L380)
    *<Null safety>*


List&lt;E> operator +
(List&lt;E> other)
_inherited_

<p>Returns the concatenation of this list and <code>other</code>.</p>
<p>Returns a new list containing the elements of this list followed by
the elements of <code>other</code>.</p>
<p>The default behavior is to return a normal growable list.
Some list types may choose to return a list of the same type as themselves
(see <code>Uint8List.+</code>);</p>

## Implementation

```dart
List<E> operator +(List<E> other) => [...this, ...other];
```


