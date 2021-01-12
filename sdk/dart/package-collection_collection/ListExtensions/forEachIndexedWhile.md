
# forEachIndexedWhile method

    *<Null safety>*


void forEachIndexedWhile
(bool action(int index, E element))


<p>Takes an action for each element and index as long as desired.</p>
<p>Calls <code>action</code> for each element along with the index in the
iteration order.
Stops iteration if <code>action</code> returns <code>false</code>.</p>

## Implementation

```dart
void forEachIndexedWhile(bool Function(int index, E element) action) {
  for (var index = 0; index < length; index++) {
    if (!action(index, this[index])) break;
  }
}
```


