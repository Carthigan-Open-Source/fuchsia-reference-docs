
# addAll method

    *<Null safety>*

- @override

void addAll
(Iterable&lt;E> elements)
_override_

<p>Adds all <code>elements</code> to the queue.</p>

## Implementation

```dart
@override
void addAll(Iterable<E> elements) {
  var modified = 0;
  for (var element in elements) {
    modified = 1;
    _add(element);
  }
  _modificationCount += modified;
}
```


