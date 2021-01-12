
# last property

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
@override
E get last => _base.last;
```

last=
(E value)  
_inherited_

<p>Updates the last position of the list to contain <code>value</code>.</p>
<p>Equivalent to <code>theList[theList.length - 1] = value;</code>.</p>
<p>The list must be non-empty.</p>

## Implementation

```dart
@override
set last(E value) {
  if (isEmpty) throw RangeError.index(0, this);
  this[length - 1] = value;
}
```

