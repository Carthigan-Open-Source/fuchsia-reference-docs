
# createRenderObject method


- @[override](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/override-constant.html)

dynamic createRenderObject
(dynamic context)



## Implementation

```dart
@override
RenderBox createRenderObject(BuildContext context) {
  if (connection?.usePlatformView == true) {
    return ChildViewRenderBox2(
      connection: connection,
      hitTestable: hitTestable,
      focusable: focusable,
    );
  } else {
    return ChildViewRenderBox(
      connection: connection,
      hitTestable: hitTestable,
      focusable: focusable,
    );
  }
}
```


