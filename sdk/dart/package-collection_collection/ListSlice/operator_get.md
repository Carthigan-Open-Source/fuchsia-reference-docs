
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
  if (source.length != _initialSize) {
    throw ConcurrentModificationError(source);
  }
  RangeError.checkValidIndex(index, this, null, length);
  return source[start + index];
}
```


