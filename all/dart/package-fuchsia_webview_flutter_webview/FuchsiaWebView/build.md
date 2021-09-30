


# build method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

dynamic build
({required dynamic context, required dynamic creationParams, required dynamic webViewPlatformCallbacksHandler, required dynamic javascriptChannelRegistry, dynamic onWebViewPlatformCreated, Set? gestureRecognizers})








## Implementation

```dart
@override
Widget build({
  required BuildContext context,
  required CreationParams creationParams,
  required WebViewPlatformCallbacksHandler webViewPlatformCallbacksHandler,
  required JavascriptChannelRegistry javascriptChannelRegistry,
  WebViewPlatformCreatedCallback? onWebViewPlatformCreated,
  Set<Factory<OneSequenceGestureRecognizer>>? gestureRecognizers,
}) {
  return _EmbeddedWebview(
    creationParams: creationParams,
    webViewPlatformCallbacksHandler: webViewPlatformCallbacksHandler,
    javascriptChannelRegistry: javascriptChannelRegistry,
    onWebViewPlatformCreated: onWebViewPlatformCreated,
    fuchsiaWebServices: fuchsiaWebServices,
  );
}
```







