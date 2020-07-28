
# passHandle method



[InterfaceHandle](../../package-fidl_fidl/InterfaceHandle-class.md)&lt;T> passHandle
()



## Implementation

```dart
InterfaceHandle&lt;T&gt; passHandle() {
  final InterfaceHandle&lt;T&gt; result = handle;
  handle = null;
  return result;
}
```


