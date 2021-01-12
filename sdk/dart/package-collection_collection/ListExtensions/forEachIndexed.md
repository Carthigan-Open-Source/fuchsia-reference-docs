
# forEachIndexed method

    *<Null safety>*


void forEachIndexed
(void action(int index, E element))


<p>Takes an action for each element.</p>
<p>Calls <code>action</code> for each element along with the index in the
iteration order.</p>

## Implementation

```dart
void forEachIndexed(void Function(int index, E element) action) {
  for (var index = 0; index < length; index++) {
    action(index, this[index]);
  }
}
```


