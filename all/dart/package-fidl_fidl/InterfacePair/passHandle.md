
# passHandle method

    *<Null safety>*


[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T>? passHandle
()



## Implementation

```dart
InterfaceHandle<T>? passHandle() {
  final InterfaceHandle<T>? result = handle;
  handle = null;
  return result;
}
```


