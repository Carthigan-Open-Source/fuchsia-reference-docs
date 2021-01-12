
# EqualityBy&lt;E, F> constructor

    *<Null safety>*



EqualityBy&lt;E, F>(F comparisonKey(E), [[Equality](../../package-collection_collection/Equality-class.md)&lt;F> inner = const DefaultEquality<Never>()])


## Implementation

```dart
EqualityBy(F Function(E) comparisonKey,
    [Equality<F> inner = const DefaultEquality<Never>()])
    : _comparisonKey = comparisonKey,
      _inner = inner;
```


