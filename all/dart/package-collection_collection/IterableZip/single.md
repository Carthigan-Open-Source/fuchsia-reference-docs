
# single property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L556)
    *<Null safety>*


List&lt;T> single
  
_inherited_

<p>Checks that this iterable has only one element, and returns that element.</p>
<p>Throws a <code>StateError</code> if <code>this</code> is empty or has more than one element.</p>

## Implementation

```dart
E get single {
  Iterator<E> it = iterator;
  if (!it.moveNext()) throw IterableElementError.noElement();
  E result = it.current;
  if (it.moveNext()) throw IterableElementError.tooMany();
  return result;
}
```


