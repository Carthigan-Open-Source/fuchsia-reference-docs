


# build method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

dynamic build
({required dynamic webViewPlatformCallbacksHandler, dynamic context, dynamic creationParams, dynamic onWebViewPlatformCreated, Set? gestureRecognizers})








## Implementation

```dart
@override
Widget build({
  required WebViewPlatformCallbacksHandler webViewPlatformCallbacksHandler,
  BuildContext? context,
  CreationParams? creationParams,
  WebViewPlatformCreatedCallback? onWebViewPlatformCreated,
  Set<Factory<OneSequenceGestureRecognizer>>? gestureRecognizers,
}) {
  return _EmbeddedWebview(
    webViewPlatformCallbacksHandler: webViewPlatformCallbacksHandler,
    creationParams: creationParams,
    onWebViewPlatformCreated: onWebViewPlatformCreated,
    fuchsiaWebServices: fuchsiaWebServices,
  );
}
```







