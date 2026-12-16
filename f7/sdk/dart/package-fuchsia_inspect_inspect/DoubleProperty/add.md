


# add method




    *[<Null safety>](https://dart.dev/null-safety)*




void add
(double delta)

_inherited_



<p>Adds <code>delta</code> to the value of this metric.</p>



## Implementation

```dart
void add(T delta) {
  _writer?.addMetric(index, delta);
}
```







