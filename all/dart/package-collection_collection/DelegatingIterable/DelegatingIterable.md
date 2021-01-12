
# DelegatingIterable&lt;E> constructor

    *<Null safety>*


const
DelegatingIterable&lt;E>(Iterable&lt;E> base)

<p>Creates a wrapper that forwards operations to <code>base</code>.</p>

## Implementation

```dart
const DelegatingIterable(Iterable<E> base) : _base = base;
```


