
# FuchsiaWebView.create constructor

    *<Null safety>*



FuchsiaWebView.create({bool usePlatformView: false, bool useSoftwareRendering: false})

<p>This constructor creates a FuchsiaWebView, parameterizing it with the desired features.</p>

## Implementation

```dart
FuchsiaWebView.create(
    {bool usePlatformView = false, bool useSoftwareRendering = false})
    : fuchsiaWebServices = FuchsiaWebServices(
          usePlatformView: usePlatformView,
          useSoftwareRendering: useSoftwareRendering);
```


