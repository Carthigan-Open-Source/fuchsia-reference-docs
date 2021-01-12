
# forEachWhile method

    *<Null safety>*


void forEachWhile
(bool action(T element))


<p>Takes an action for each element as long as desired.</p>
<p>Calls <code>action</code> for each element.
Stops iteration if <code>action</code> returns <code>false</code>.</p>

## Implementation

```dart
void forEachWhile(bool Function(T element) action) {
  for (var element in this) {
    if (!action(element)) break;
  }
}
```


