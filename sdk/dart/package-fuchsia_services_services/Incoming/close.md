
# close method



[Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;[int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html)> close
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


