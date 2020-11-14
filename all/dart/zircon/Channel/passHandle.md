
# passHandle method

    *<Null safety>*


[Handle](../../zircon/Handle-class.md)? passHandle
()
_inherited_


## Implementation

```dart
Handle? passHandle() {
  final Handle? result = _handle;
  _handle = null;
  return result;
}
```


