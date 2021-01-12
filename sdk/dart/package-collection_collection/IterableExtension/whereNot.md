
# whereNot method

    *<Null safety>*


Iterable&lt;T> whereNot
(bool test(T element))


<p>The elements that do not satisfy <code>test</code>.</p>

## Implementation

```dart
Iterable<T> whereNot(bool Function(T element) test) =>
    where((element) => !test(element));
```


