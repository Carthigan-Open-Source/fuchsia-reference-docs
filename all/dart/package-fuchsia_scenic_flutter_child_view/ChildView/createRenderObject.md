
# createRenderObject method


- @override

dynamic createRenderObject
(dynamic context)



## Implementation

```dart
@override
RenderBox createRenderObject(BuildContext context) {
  return ChildViewRenderBox(
    connection: connection,
    hitTestable: hitTestable,
    focusable: focusable,
  );
}
```


