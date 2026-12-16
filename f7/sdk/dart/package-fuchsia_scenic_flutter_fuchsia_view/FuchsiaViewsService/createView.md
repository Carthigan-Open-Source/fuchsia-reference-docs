


# createView method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;void> createView
(int viewId, {bool hitTestable = true, bool focusable = true, dynamic viewOcclusionHint = Rect.zero})





<p>Creates a platform view with <code>viewId</code> and given properties.</p>



## Implementation

```dart
Future<void> createView(
  int viewId, {
  bool hitTestable = true,
  bool focusable = true,
  Rect viewOcclusionHint = Rect.zero,
}) async {
  final Map<String, dynamic> args = <String, dynamic>{
    'viewId': viewId,
    'hitTestable': hitTestable,
    'focusable': focusable,
    'viewOcclusionHintLTRB': <double>[
      viewOcclusionHint.left,
      viewOcclusionHint.top,
      viewOcclusionHint.right,
      viewOcclusionHint.bottom
    ],
  };
  return platformViewChannel.invokeMethod('View.create', args);
}
```







