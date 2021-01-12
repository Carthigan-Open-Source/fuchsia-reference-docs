
# length property

    *<Null safety>*


int length
  
_override_

<p>Returns the number of elements in the iterable.</p>
<p>This is an efficient operation that doesn't require iterating through
the elements.</p>

## Implementation

```dart
@override
int get length => _disjoint
    ? _sets.fold(0, (length, set) => length + set.length)
    : _iterable.length;
```


