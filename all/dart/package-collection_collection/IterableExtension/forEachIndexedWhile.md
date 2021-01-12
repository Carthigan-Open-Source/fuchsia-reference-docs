
# forEachIndexedWhile method

    *<Null safety>*


void forEachIndexedWhile
(bool action(int index, T element))


<p>Takes an action for each element and index as long as desired.</p>
<p>Calls <code>action</code> for each element along with the index in the
iteration order.
Stops iteration if <code>action</code> returns <code>false</code>.</p>

## Implementation

```dart
void forEachIndexedWhile(bool Function(int index, T element) action) {
  var index = 0;
  for (var element in this) {
    if (!action(index++, element)) break;
  }
}
```


