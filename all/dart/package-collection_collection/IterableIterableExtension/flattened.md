
# flattened property

    *<Null safety>*


Iterable&lt;T> flattened
  


<p>The sequential elements of each iterable in this iterable.</p>
<p>Iterates the elements of this iterable.
For each one, which is itself an iterable,
all the elements of that are emitted
on the returned iterable, before moving on to the next element.</p>

## Implementation

```dart
Iterable<T> get flattened sync* {
  for (var elements in this) {
    yield* elements;
  }
}
```


