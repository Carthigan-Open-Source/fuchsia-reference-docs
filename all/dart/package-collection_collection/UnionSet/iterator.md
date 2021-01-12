
# iterator property

    *<Null safety>*


Iterator&lt;E> iterator
  
_override_

<p>Provides an iterator that iterates over the elements of this set.</p>
<p>The order of iteration is defined by the individual <code>Set</code> implementation,
but must be consistent between changes to the set.</p>

## Implementation

```dart
@override
Iterator<E> get iterator => _iterable.iterator;
```


