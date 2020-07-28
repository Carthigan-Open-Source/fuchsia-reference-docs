
# updateRenderObject method


- @override

void updateRenderObject
(dynamic context, dynamic renderObject)



## Implementation

```dart
@override
void updateRenderObject(BuildContext context, RenderObject renderObject) {
  assert(renderObject is ChildViewRenderBox);
  if (renderObject is ChildViewRenderBox) {
    renderObject
      ..connection = connection
      ..hitTestable = hitTestable
      ..focusable = focusable;
  }
}
```


