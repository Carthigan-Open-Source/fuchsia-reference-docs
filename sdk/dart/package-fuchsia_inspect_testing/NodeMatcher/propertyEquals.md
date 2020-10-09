
# propertyEquals method



[PropertyMatcher](../../package-fuchsia_inspect_testing/PropertyMatcher-class.md) propertyEquals
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) name, dynamic val)


<p>Checks that a property of this node equals the given value.</p>

## Implementation

```dart
PropertyMatcher propertyEquals(String name, dynamic val) {
  return property(name)..equals(val);
}
```


