
# startupContext property

    *<Null safety>*


[StartupContext](../../package-fuchsia_services_services/StartupContext-class.md) startupContext
  
_@visibleForTesting_

<p>Returns the <a href="../../package-fuchsia_services_services/StartupContext-class.md">StartupContext</a> used to connect to required services.</p>

## Implementation

```dart
@visibleForTesting
StartupContext get startupContext =>
    _startupContext ??= StartupContext.fromStartupInfo();
```


