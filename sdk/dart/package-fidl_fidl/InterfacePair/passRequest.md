
# passRequest method

    *<Null safety>*


[InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T>? passRequest
()



## Implementation

```dart
InterfaceRequest<T>? passRequest() {
  final InterfaceRequest<T>? result = request;
  request = null;
  return result;
}
```


