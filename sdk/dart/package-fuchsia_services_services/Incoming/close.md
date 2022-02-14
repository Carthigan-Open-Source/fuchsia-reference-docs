


# close method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;void> close
()





<p>Terminates connection and return Zircon status.</p>



## Implementation

```dart
Future<void> close() async {
  await _dirProxy.close();
  _dirProxy.ctrl.close();
}
```







