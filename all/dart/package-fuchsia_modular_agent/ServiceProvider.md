
# ServiceProvider&lt;T extends Service> typedef



[FutureOr](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-async/FutureOr-class.html)&lt;T> ServiceProvider
()

<p>The service provider function that is responsible to return a service that
will be exposed upon receiving a service request. Where <code>T</code> represents the
service type.</p>

## Implementation

```dart
typedef ServiceProvider<T extends Service> = FutureOr<T> Function();
```

