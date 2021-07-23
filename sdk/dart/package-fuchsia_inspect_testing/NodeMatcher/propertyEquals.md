


# propertyEquals method




    *[<Null safety>](https://dart.dev/null-safety)*




[PropertyMatcher](../../package-fuchsia_inspect_testing/PropertyMatcher-class.md) propertyEquals
(String name, dynamic val)





<p>Checks that a property of this node equals the given value.</p>



## Implementation

```dart
PropertyMatcher propertyEquals(String name, dynamic val) {
  return property(name)..equals(val);
}
```







