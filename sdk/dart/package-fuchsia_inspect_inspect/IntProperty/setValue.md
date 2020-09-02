
# setValue method


- @override

void setValue
([int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) value)
_inherited_

<p>Sets the value of this <code>Property</code>.</p>

## Implementation

```dart
@override
void setValue(T value) {
  _writer?.setMetric(index, value);
}
```


