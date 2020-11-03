
# validate method

    *<Null safety>*


void validate
(T value)



## Implementation

```dart
void validate(T value) {
  _throwIfCountMismatch(value.length, elementCount);
}
```


