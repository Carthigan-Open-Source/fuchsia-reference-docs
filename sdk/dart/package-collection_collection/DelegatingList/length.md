
# length property

    *<Null safety>*


int length
  
_inherited_

<p>Returns the number of elements in <a href="../../package-collection_collection/DelegatingList-class.md">this</a>.</p>
<p>Counting all elements may involve iterating through all elements and can
therefore be slow.
Some iterables have a more efficient way to find the number of elements.</p>

## Implementation

```dart
@override
int get length => _base.length;
```

length=
(int newLength)  
_override_

<p>Changes the length of this list.</p>
<p>If <code>newLength</code> is greater than
the current length, entries are initialized to <code>null</code>.
Increasing the length fails if the element type does not allow <code>null</code>.</p>
<p>Throws an <code>UnsupportedError</code> if the list is fixed-length or
if attempting tp enlarge the list when <code>null</code> is not a valid element.</p>

## Implementation

```dart
@override
set length(int newLength) {
  _base.length = newLength;
}
```

