
# operator [] method

    *<Null safety>*

- @override

T operator []
(int index)
_override_

<p>Returns the object at the given <code>index</code> in the list
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.</p>

## Implementation

```dart
@override
T operator [](int index) {
  var initialIndex = index;
  for (var i = 0; i < _lists.length; i++) {
    var list = _lists[i];
    if (index < list.length) {
      return list[index];
    }
    index -= list.length;
  }
  throw RangeError.index(initialIndex, this, 'index', null, length);
}
```


