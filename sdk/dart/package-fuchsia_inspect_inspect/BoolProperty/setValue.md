
# setValue method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

void setValue
([bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) value)


<p>Sets the value of this <code>Property</code>.</p>

## Implementation

```dart
@override
void setValue(bool value) {
  _writer?.setBool(index, value);
}
```


