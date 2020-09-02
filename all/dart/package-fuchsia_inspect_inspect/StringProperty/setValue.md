
# setValue method


- @override

void setValue
([String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html) value)
_inherited_

<p>Sets the value of this <code>Property</code>.</p>

## Implementation

```dart
@override
void setValue(T value) {
  _writer?.setBufferProperty(index, value);
}
```


