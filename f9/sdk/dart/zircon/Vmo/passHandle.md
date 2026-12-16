


# passHandle method








[Handle](../../zircon/Handle-class.md) passHandle
()

_<span class="feature inherited">inherited</span>_






## Implementation

```dart
Handle? passHandle() {
  final Handle? result = _handle;
  _handle = null;
  return result;
}
```







