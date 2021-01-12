
# operator []= method

    *<Null safety>*

- @override

void operator []=
(int index, E value)
_override_

<p>Sets the value at the given <code>index</code> in the list to <code>value</code>
or throws a <code>RangeError</code> if <code>index</code> is out of bounds.</p>

## Implementation

```dart
@override
void operator []=(int index, E value) {
  _base[index] = value;
}
```


