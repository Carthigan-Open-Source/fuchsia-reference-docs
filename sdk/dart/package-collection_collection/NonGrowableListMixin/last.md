
# last property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/core/iterable.dart#L539)
    *<Null safety>*


E last
  
_inherited_

<p>Returns the last element.</p>
<p>Throws a <code>StateError</code> if <code>this</code> is empty.
Otherwise may iterate through the elements and returns the last one
seen.
Some iterables may have more efficient ways to find the last element
(for example a list can directly access the last element,
without iterating through the previous ones).</p>

## Implementation

```dart
E get last {
  Iterator<E> it = iterator;
  if (!it.moveNext()) {
    throw IterableElementError.noElement();
  }
  E result;
  do {
    result = it.current;
  } while (it.moveNext());
  return result;
}
```

last=
(E value)  
_inherited_

<p>Updates the last position of the list to contain <code>value</code>.</p>
<p>Equivalent to <code>theList[theList.length - 1] = value;</code>.</p>
<p>The list must be non-empty.</p>

## Implementation

```dart
void set last(E value);
```

