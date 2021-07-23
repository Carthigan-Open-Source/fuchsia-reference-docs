


# FuchsiaWebView.create constructor




    *[<Null safety>](https://dart.dev/null-safety)*



FuchsiaWebView.create({bool useSoftwareRendering = false})


<p>This constructor creates a FuchsiaWebView, parameterizing it with the desired features.</p>



## Implementation

```dart
FuchsiaWebView.create({bool useSoftwareRendering = false})
    : fuchsiaWebServices =
          FuchsiaWebServices(useSoftwareRendering: useSoftwareRendering);
```







