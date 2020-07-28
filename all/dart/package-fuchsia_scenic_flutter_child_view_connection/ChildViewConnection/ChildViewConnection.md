
# ChildViewConnection constructor




ChildViewConnection(dynamic viewHolderToken, {[ChildViewConnectionCallback](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md) onAvailable, [ChildViewConnectionCallback](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionCallback.md) onUnavailable, [ChildViewConnectionStateCallback](../../package-fuchsia_scenic_flutter_child_view_connection/ChildViewConnectionStateCallback.md) onStateChanged})

<p>Creates this connection from a ViewHolderToken.</p>

## Implementation

```dart
ChildViewConnection(ViewHolderToken viewHolderToken,
    {ChildViewConnectionCallback onAvailable,
    ChildViewConnectionCallback onUnavailable,
    ChildViewConnectionStateCallback onStateChanged})
    : assert(viewHolderToken?.value != null) {
  if (viewHolderToken.value.isValid) {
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


