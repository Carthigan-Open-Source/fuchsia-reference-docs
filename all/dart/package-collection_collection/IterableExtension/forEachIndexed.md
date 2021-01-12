
# forEachIndexed method

    *<Null safety>*


void forEachIndexed
(void action(int index, T element))


<p>Takes an action for each element.</p>
<p>Calls <code>action</code> for each element along with the index in the
iteration order.</p>

## Implementation

```dart
void forEachIndexed(void Function(int index, T element) action) {
  var index = 0;
  for (var element in this) {
    action(index++, element);
  }
}
```


