
# connect method

    *<Null safety>*


Future&lt;void> connect
({bool? hitTestable, bool? focusable})


<p>Called by <code>ChildViewRenderBox2</code> when the platform view is ready to
be initialized.</p>

## Implementation

```dart
Future<void> connect({bool? hitTestable, bool? focusable}) async {
  final args = <String, dynamic>{
    'viewId': viewId,
    'hitTestable': hitTestable,
    'focusable': focusable,
  };
  await _platformViewChannel.invokeMethod('View.create', args);
}
```


