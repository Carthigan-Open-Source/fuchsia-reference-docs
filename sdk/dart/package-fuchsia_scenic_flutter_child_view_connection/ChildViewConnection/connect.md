
# connect method



[Future](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-async/Future-class.html)&lt;void> connect
({[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) hitTestable, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable})


<p>Called by <code>ChildViewRenderBox2</code> when the platform view is ready to
be initialized.</p>

## Implementation

```dart
Future<void> connect({bool hitTestable, bool focusable}) async {
  final args = <String, dynamic>{
    'viewId': viewId,
    'hitTestable': hitTestable,
    'focusable': focusable,
  };
  await _platformViewChannel.invokeMethod('View.create', args);
  onAvailable?.call(this);
}
```


