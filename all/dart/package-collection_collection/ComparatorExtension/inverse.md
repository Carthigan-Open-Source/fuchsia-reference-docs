
# inverse property

    *<Null safety>*


Comparator&lt;T> inverse
  


<p>The inverse ordering of this comparator.</p>

## Implementation

```dart
Comparator<T> get inverse => (T a, T b) => this(b, a);
```


