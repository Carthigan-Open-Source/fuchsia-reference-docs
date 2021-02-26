
# ServiceProvider&lt;T extends Service> typedef

    *<Null safety>*


FutureOr&lt;T>? ServiceProvider
()

<p>The service provider function that is responsible to return a service that
will be exposed upon receiving a service request. Where <code>T</code> represents the
service type.</p>

## Implementation

```dart
typedef ServiceProvider<T extends Service> = FutureOr<T>? Function();
```

