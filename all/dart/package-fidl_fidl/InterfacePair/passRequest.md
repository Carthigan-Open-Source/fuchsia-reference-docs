
# passRequest method



[InterfaceRequest](../../package-fidl_fidl/InterfaceRequest-class.md)&lt;T> passRequest
()



## Implementation

```dart
InterfaceRequest&lt;T&gt; passRequest() {
  final InterfaceRequest&lt;T&gt; result = request;
  request = null;
  return result;
}
```


