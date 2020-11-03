
# validate method

    *<Null safety>*


void validate
(String value)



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


