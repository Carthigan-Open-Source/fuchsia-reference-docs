
# subtract method



void subtract
([double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) delta)
_inherited_

<p>Subtracts <code>delta</code> from the value of this metric.</p>

## Implementation

```dart
void subtract(T delta) {
  _writer?.subMetric(index, delta);
}
```


