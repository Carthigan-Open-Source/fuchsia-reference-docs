
# disconnect method

    *<Null safety>*


Future&lt;void> disconnect
()


<p>Disconnects the view from the <code>ViewHolderToken</code>.</p>
<p>This should not be called in <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController/onViewDisconnected.md">onViewDisconnected</a> callback. The need to
disconnect, without exiting the underlying component is rare. Most views
are closed by first exiting their component, in which case the callback
<code>onViewDisconnect</code> is invoked.</p>

## Implementation

```dart
Future<void> disconnect() async {
  final Map<String, dynamic> args = <String, dynamic>{
    'viewId': viewId,
  };
  await platformViewChannel.invokeMethod('View.dispose', args);
  onViewDisconnected?.call(this);
}
```


