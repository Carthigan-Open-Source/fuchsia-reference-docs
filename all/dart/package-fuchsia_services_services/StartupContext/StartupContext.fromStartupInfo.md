
# StartupContext.fromStartupInfo constructor

    *<Null safety>*



StartupContext.fromStartupInfo()

<p>Creates a startup context from the process startup info.</p>
<p>Returns a cached <a href="../../package-fuchsia_services_services/StartupContext-class.md">StartupContext</a> instance associated with the currently
running component if one was already created.</p>
<p>Authors should use this method of obtaining the <a href="../../package-fuchsia_services_services/StartupContext-class.md">StartupContext</a> instead
of instantiating one on their own as it will bind and connect to all the
underlying services for them.</p>

## Implementation

```dart
factory StartupContext.fromStartupInfo() {
  return _startupContext ??= StartupContextImpl.fromStartupInfo();
}
```


