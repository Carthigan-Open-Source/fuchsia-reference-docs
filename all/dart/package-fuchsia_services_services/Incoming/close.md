


# close method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;int> close
()





<p>Terminates connection and return Zircon status.</p>



## Implementation

```dart
Future<int> close() async {
  final status = await _dirProxy.close();
  _dirProxy.ctrl.close();
  return status;
}
```







