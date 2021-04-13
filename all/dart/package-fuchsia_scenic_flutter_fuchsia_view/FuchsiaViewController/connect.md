
# connect method

    *<Null safety>*


Future&lt;void> connect
({bool hitTestable: true, bool focusable: true, dynamic viewInsets: Rect.zero})


<p>Connects to the platform view given it's <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaViewController/viewId.md">viewId</a>.</p>
<p>Called by <a href="../../package-fuchsia_scenic_flutter_fuchsia_view/FuchsiaView-class.md">FuchsiaView</a> when the platform view is ready to be initialized
and should not be called directly.</p>

## Implementation

```dart
Future<void> connect({
  bool hitTestable = true,
  bool focusable = true,
  Rect viewInsets = Rect.zero,
}) async {
  if (_whenConnected.isCompleted) return;

  // Setup callbacks for receiving view events.
  platformViewChannel.setMethodCallHandler((call) async {
    switch (call.method) {
      case 'View.viewConnected':
        _whenConnected.complete();
        onViewConnected?.call(this);
        break;
      case 'View.viewDisconnected':
        _whenConnected = Completer();
        onViewDisconnected?.call(this);
        break;
      case 'View.viewStateChanged':
        onViewStateChanged?.call(this, call.arguments['state'] ?? false);
        break;
      default:
        print('Unknown method call from platform view channel: $call');
    }
  });

  // Now send a create message to the platform view.
  final Map<String, dynamic> args = <String, dynamic>{
    'viewId': viewId,
    'hitTestable': hitTestable,
    'focusable': focusable,
    'viewInsetsLTRB': <double>[
      viewInsets.left,
      viewInsets.top,
      viewInsets.right,
      viewInsets.bottom
    ],
  };
  return platformViewChannel.invokeMethod('View.create', args);
}
```


