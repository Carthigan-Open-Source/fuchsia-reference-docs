
# ChildViewConnection constructor




ChildViewConnection(dynamic viewHolderToken, {dynamic viewRef, [ChildViewConnectionCallback](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md) onAvailable, [ChildViewConnectionCallback](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md) onUnavailable, [ChildViewConnectionStateCallback](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionStateCallback.md) onStateChanged, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) usePlatformView: false})

<p>Creates this connection from a ViewHolderToken.</p>

## Implementation

```dart
ChildViewConnection(
  this.viewHolderToken, {
  this.viewRef,
  this.onAvailable,
  this.onUnavailable,
  this.onStateChanged,
  this.usePlatformView = false,
})  : assert(viewHolderToken?.value != null),
      assert(viewRef == null || viewRef.reference.handle.isValid) {
  if (viewHolderToken.value.isValid && !usePlatformView) {
    _sceneHost = SceneHost(
        viewHolderToken.value.passHandle(),
        (onAvailable == null)
            ? null
            : () {
                onAvailable(this);
              },
        (onUnavailable == null)
            ? null
            : () {
                onUnavailable(this);
              },
        (onStateChanged == null)
            ? null
            : (bool state) {
                onStateChanged(this, state);
              });
  }
}
```


