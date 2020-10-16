
# FuchsiaWebView.create constructor




FuchsiaWebView.create({[bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) usePlatformView: false, [bool](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/bool-class.html) useSoftwareRendering: false})

<p>This constructor creates a FuchsiaWebView, parameterizing it with the desired features.</p>

## Implementation

```dart
FuchsiaWebView.create(
    {bool usePlatformView = false, bool useSoftwareRendering = false})
    : fuchsiaWebServices = FuchsiaWebServices(
          usePlatformView: usePlatformView,
          useSoftwareRendering: useSoftwareRendering);
```


