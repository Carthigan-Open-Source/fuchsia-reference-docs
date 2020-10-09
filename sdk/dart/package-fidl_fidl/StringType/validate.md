
# validate method



void validate
([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) value)



## Implementation

```dart
void validate(String value) {
  if (value == null) {
    _throwIfNotNullable(nullable);
    return;
  }
  _throwIfExceedsLimit(value.length, maybeElementCount);
}
```


