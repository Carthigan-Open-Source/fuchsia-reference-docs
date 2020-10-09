
# setChildProperties method



void setChildProperties
([double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) width, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) height, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetTop, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetRight, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetBottom, [double](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/double-class.html) insetLeft, {[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) focusable: true})


<p>Sets properties on the remote Scene represented by this connection.</p>

## Implementation

```dart
void setChildProperties(double width, double height, double insetTop,
    double insetRight, double insetBottom, double insetLeft,
    {bool focusable = true}) {
  _sceneHost?.setProperties(
      width, height, insetTop, insetRight, insetBottom, insetLeft, focusable);
}
```


