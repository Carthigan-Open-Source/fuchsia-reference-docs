
# addFirst method

    *<Null safety>*

- @override

void addFirst
(E element)
_override_

<p>Adds <code>value</code> at the beginning of the queue.</p>

## Implementation

```dart
@override
void addFirst(E element) {
  _head = (_head - 1) & (_table.length - 1);
  _table[_head] = element;
  if (_head == _tail) _grow();
}
```


