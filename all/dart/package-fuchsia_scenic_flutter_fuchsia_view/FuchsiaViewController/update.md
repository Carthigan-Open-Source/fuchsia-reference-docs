
# update method

    *<Null safety>*


Future&lt;void> update
({bool focusable: true, bool hitTestable: true, dynamic viewInsets: Rect.zero})


<p>Updates properties on the platform view given it's <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController/viewId.md">viewId</a>.</p>
<p>Called by <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaView-class.md">FuchsiaView</a> when the <code>focusable</code> or <code>hitTestable</code> or
<code>viewInsets</code> properties are changed.</p>

## Implementation

```dart
Future<void> update({
  bool focusable = true,
  bool hitTestable = true,
  Rect viewInsets = Rect.zero,
}) async {
  final args = <String, dynamic>{
    'viewId': viewId,
    'hitTestable': hitTestable,
    'focusable': focusable,
    'viewInsetsLTRB': <double>[
      viewInsets.left,
      viewInsets.top,
      viewInsets.right,
      viewInsets.bottom
    ],
  };
  return platformViewChannel.invokeMethod('View.update', args);
}
```


