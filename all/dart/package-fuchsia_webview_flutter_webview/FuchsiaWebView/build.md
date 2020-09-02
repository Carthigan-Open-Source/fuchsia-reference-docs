
# build method


- @override

dynamic build
({@required dynamic webViewPlatformCallbacksHandler, dynamic context, dynamic creationParams, dynamic onWebViewPlatformCreated, [Set](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/Set-class.html) gestureRecognizers})



## Implementation

```dart
@override
Widget build({
  @required WebViewPlatformCallbacksHandler webViewPlatformCallbacksHandler,
  BuildContext context,
  CreationParams creationParams,
  WebViewPlatformCreatedCallback onWebViewPlatformCreated,
  Set<Factory<OneSequenceGestureRecognizer>> gestureRecognizers,
}) {
  assert(webViewPlatformCallbacksHandler != null);
  return _EmbeddedWebview(
    webViewPlatformCallbacksHandler: webViewPlatformCallbacksHandler,
    creationParams: creationParams,
    onWebViewPlatformCreated: onWebViewPlatformCreated,
    fuchsiaWebServices: fuchsiaWebServices,
  );
}
```


