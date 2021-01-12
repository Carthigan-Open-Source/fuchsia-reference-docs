
# forEachWhile method

    *<Null safety>*


void forEachWhile
(bool action(E element))


<p>Takes an action for each element as long as desired.</p>
<p>Calls <code>action</code> for each element.
Stops iteration if <code>action</code> returns <code>false</code>.</p>

## Implementation

```dart
void forEachWhile(bool Function(E element) action) {
  for (var index = 0; index < length; index++) {
    if (!action(this[index])) break;
  }
}
```


