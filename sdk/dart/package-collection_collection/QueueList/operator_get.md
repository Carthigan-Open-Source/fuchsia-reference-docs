
# operator [] method

    *<Null safety>*

- @override

E operator []
(int index)
_override_

<p>Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.</p>

## Implementation

```dart
@override
E operator [](int index) {
  if (index < 0 || index >= length) {
    throw RangeError('Index $index must be in the range [0..$length).');
  }

  return _table[(_head + index) & (_table.length - 1)] as E;
}
```


