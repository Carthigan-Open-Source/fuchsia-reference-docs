
# add method



void add
([double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) delta)
_inherited_

<p>Adds <code>delta</code> to the value of this metric.</p>

## Implementation

```dart
void add(T delta) {
  _writer?.addMetric(index, delta);
}
```


