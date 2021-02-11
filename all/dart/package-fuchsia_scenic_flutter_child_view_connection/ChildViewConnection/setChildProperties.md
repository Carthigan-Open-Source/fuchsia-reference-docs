
# setChildProperties method

    *<Null safety>*


void setChildProperties
(double width, double height, double insetTop, double insetRight, double insetBottom, double insetLeft, {bool focusable: true})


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


