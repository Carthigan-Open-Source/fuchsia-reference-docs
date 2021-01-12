
# isEmpty property

    *<Null safety>*


bool isEmpty
  
_override_

<p>Returns <code>true</code> if there are no elements in this collection.</p>
<p>May be computed by checking if <code>iterator.moveNext()</code> returns <code>false</code>.</p>

## Implementation

```dart
@override
bool get isEmpty => _iterables.every((i) => i.isEmpty);
```


