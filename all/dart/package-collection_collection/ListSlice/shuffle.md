
# shuffle method

    *<Null safety>*

- @override

void shuffle
([Random? random])
_override_

<p>Shuffles the elements of this list randomly.</p>

## Implementation

```dart
@override
void shuffle([Random? random]) {
  if (source.length != _initialSize) {
    throw ConcurrentModificationError(source);
  }
  algorithms.shuffle(source, start, end, random);
}
```


