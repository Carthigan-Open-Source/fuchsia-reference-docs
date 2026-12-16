


# propertyNotEquals method




    *[<Null safety>](https://dart.dev/null-safety)*




[PropertyMatcher](../../package-fuchsia_inspect_testing/PropertyMatcher-class.md) propertyNotEquals
(String name, dynamic val)





<p>Checks that a property of this node exists but does not equal the given value.</p>



## Implementation

```dart
PropertyMatcher propertyNotEquals(String name, dynamic val) {
  return property(name)..notEquals(val);
}
```







