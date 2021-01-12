
# single property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/set.dart#L123)
    *<Null safety>*


E single
  
_inherited_

<p>Checks that this iterable has only one element, and returns that element.</p>
<p>Throws a <code>StateError</code> if <code>this</code> is empty or has more than one element.</p>

## Implementation

```dart
E get single {
  if (length > 1) throw IterableElementError.tooMany();
  Iterator<E> it = iterator;
  if (!it.moveNext()) throw IterableElementError.noElement();
  E result = it.current;
  return result;
}
```


