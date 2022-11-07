


# update method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;void> update
({bool focusable = true, bool hitTestable = true, dynamic viewOcclusionHint = Rect.zero})





<p>Updates properties on the platform view given it's <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController/viewId.md">viewId</a>.</p>
<p>Called by <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaView-class.md">FuchsiaView</a> when the <code>focusable</code> or <code>hitTestable</code> or
<code>viewOcclusionHint</code> properties are changed.  This MUST NOT be called
directly.</p>



## Implementation

```dart
Future<void> update({
  bool focusable = true,
  bool hitTestable = true,
  Rect viewOcclusionHint = Rect.zero,
}) async {
  return FuchsiaViewsService.instance.updateView(
    viewId,
    hitTestable: hitTestable,
    focusable: focusable,
    viewOcclusionHint: viewOcclusionHint,
  );
}
```







