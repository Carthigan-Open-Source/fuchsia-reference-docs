
# Intent constructor




Intent({@required [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) action, [String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) handler})

<p>Creates an <a href="../../package-fuchsia_modular_module/Intent-class.md">Intent</a> that is used to start
a module which can handle the specified action.
If an explicit handler is not set the modular framework
will search for an appropriate handler for the given action.</p>

## Implementation

```dart
Intent({
  @required String action,
  String handler,
}) : super(
        action: action,
        handler: handler,
        parameters: [],
      );
```


