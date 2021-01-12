
# first property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L521)
    *<Null safety>*


List&lt;T> first
  
_inherited_

<p>Returns the first element.</p>
<p>Throws a <code>StateError</code> if <code>this</code> is empty.
Otherwise returns the first element in the iteration order,
equivalent to <code>this.elementAt(0)</code>.</p>

## Implementation

```dart
E get first {
  Iterator<E> it = iterator;
  if (!it.moveNext()) {
    throw IterableElementError.noElement();
  }
  return it.current;
}
```


