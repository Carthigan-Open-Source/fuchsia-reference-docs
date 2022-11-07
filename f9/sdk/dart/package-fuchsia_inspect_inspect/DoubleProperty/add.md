


# add method




    *[<Null safety>](https://dart.dev/null-safety)*




void add
(double delta)

_<span class="feature inherited">inherited</span>_



<p>Adds <code>delta</code> to the value of this metric.</p>



## Implementation

```dart
void add(T delta) {
  _writer?.addMetric(index, delta);
}
```







