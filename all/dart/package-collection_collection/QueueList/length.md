
# length property

    *<Null safety>*


int length
  


<p>Returns the number of elements in the iterable.</p>
<p>This is an efficient operation that doesn't require iterating through
the elements.</p>

## Implementation

```dart
@override
int get length => (_tail - _head) & (_table.length - 1);
```

length=
(int value)  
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
set length(int value) {
  if (value < 0) throw RangeError('Length $value may not be negative.');
  if (value > length && null is! E) {
    throw UnsupportedError(
        'The length can only be increased when the element type is '
        'nullable, but the current element type is `$E`.');
  }

  var delta = value - length;
  if (delta >= 0) {
    if (_table.length <= value) {
      _preGrow(value);
    }
    _tail = (_tail + delta) & (_table.length - 1);
    return;
  }

  var newTail = _tail + delta; // [delta] is negative.
  if (newTail >= 0) {
    _table.fillRange(newTail, _tail, null);
  } else {
    newTail += _table.length;
    _table.fillRange(0, _tail, null);
    _table.fillRange(newTail, _table.length, null);
  }
  _tail = newTail;
}
```

