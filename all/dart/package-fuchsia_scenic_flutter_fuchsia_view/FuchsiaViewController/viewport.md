


# viewport property




    *[<Null safety>](https://dart.dev/null-safety)*




dynamic viewport
  




<p>Returns the viewport rect of the child view in parent's coordinates.</p>
<p>This only works if there is one and only one widget that has the <code>Key</code>
set to <code>GlobalObjectKey</code> using this constroller's instance. <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaView-class.md">FuchsiaView</a>
set's its <code>key</code> to the controller instance passed to it.</p>
<p>Returns <code>null</code> if the child view has not been rendered.</p>
<p>Note: this viewport is <em>not</em> used by the injector, not needed there.</p>



## Implementation

```dart
Rect? get viewport {
  final key = GlobalObjectKey(this);
  RenderBox? box = key.currentContext?.findRenderObject() as RenderBox?;
  if (box?.hasSize == true) {
    final offset = box!.localToGlobal(Offset.zero);
    return offset & box.size;
  }
  return null;
}
```








