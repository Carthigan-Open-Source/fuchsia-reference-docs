
# length property

    *<Null safety>*


int length
  
_override_

<p>The number of objects in this list.</p>
<p>The valid indices for a list are <code>0</code> through <code>length - 1</code>.</p>

## Implementation

```dart
final int length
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
  throw UnsupportedError('Cannot change the length of a fixed-length list');
}
```

