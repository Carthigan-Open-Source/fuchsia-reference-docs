
# first property

[view source](https://github.com/dart-lang/sdk/blob/1a18fff9ad2ee79095f8b92d76f714cb666a3384/sdk/lib/collection/list.dart#L98)
    *<Null safety>*


E first
  
_inherited_

<p>Returns the first element.</p>
<p>Throws a <code>StateError</code> if <code>this</code> is empty.
Otherwise returns the first element in the iteration order,
equivalent to <code>this.elementAt(0)</code>.</p>

## Implementation

```dart
E get first {
  if (length == 0) throw IterableElementError.noElement();
  return this[0];
}
```

first=
(E value)  
_inherited_

<p>Updates the first position of the list to contain <code>value</code>.</p>
<p>Equivalent to <code>theList[0] = value;</code>.</p>
<p>The list must be non-empty.</p>

## Implementation

```dart
void set first(E value) {
  if (length == 0) throw IterableElementError.noElement();
  this[0] = value;
}
```

