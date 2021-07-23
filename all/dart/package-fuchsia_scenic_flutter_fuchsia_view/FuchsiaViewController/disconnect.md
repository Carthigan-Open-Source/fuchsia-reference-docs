


# disconnect method




    *[<Null safety>](https://dart.dev/null-safety)*




Future&lt;void> disconnect
()





<p>Disconnects the view from the <code>ViewHolderToken</code>.</p>
<p>This should not be called in <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController/onViewDisconnected.md">onViewDisconnected</a> callback. The need to
disconnect, without exiting the underlying component is rare. Most views
are closed by first exiting their component, in which case the callback
<code>onViewDisconnect</code> is invoked.  This MUST NOT be called directly.</p>



## Implementation

```dart
Future<void> disconnect() async {
  fuchsiaViewsService.deregister(viewId);
  await fuchsiaViewsService.destroyView(viewId);
  onViewDisconnected?.call(this);
}
```







