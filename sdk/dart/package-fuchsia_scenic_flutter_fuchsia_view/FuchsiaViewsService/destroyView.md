


# destroyView method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;void> destroyView
(int viewId)





<p>Destroys the platform view associated with <code>viewId</code>.</p>



## Implementation

```dart
Future<void> destroyView(int viewId) async {
  final Map<String, dynamic> args = <String, dynamic>{
    'viewId': viewId,
  };
  return platformViewChannel.invokeMethod('View.dispose', args);
}
```







