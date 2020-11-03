
# validate method

    *<Null safety>*


void validate
(T value)



## Implementation

```dart
void validate(T value) {
  if (value == null) {
    _throwIfNotNullable(nullable);
    return;
  }
  _throwIfExceedsLimit(value.length, maybeElementCount);
}
```


