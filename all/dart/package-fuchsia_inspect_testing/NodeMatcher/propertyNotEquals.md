
# propertyNotEquals method



[PropertyMatcher](../../package-fuchsia_inspect_testing/PropertyMatcher-class.md) propertyNotEquals
([String](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/String-class.html) name, dynamic val)


<p>Checks that a property of this node exists but does not equal the given value.</p>

## Implementation

```dart
PropertyMatcher propertyNotEquals(String name, dynamic val) {
  return property(name)..notEquals(val);
}
```


