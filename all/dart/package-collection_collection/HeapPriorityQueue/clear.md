
# clear method

    *<Null safety>*

- @override

void clear
()
_override_

<p>Removes all the elements from this queue.</p>

## Implementation

```dart
@override
void clear() {
  _modificationCount++;
  _queue = const [];
  _length = 0;
}
```


