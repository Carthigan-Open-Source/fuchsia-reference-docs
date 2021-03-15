
# ComponentContext.from constructor

    *<Null safety>*



ComponentContext.from(dynamic startupInfo)

<p>Creates a component context from <code>fidl_sys.StartupInfo</code>.</p>
<p>Typically used for testing or by implementations of <code>fidl_sys.Runner</code> to
obtain the <a href="../../package-fuchsia_services_services/ComponentContext-class.md">ComponentContext</a> for components being run by the runner.</p>

## Implementation

```dart
factory ComponentContext.from(fidl_sys.StartupInfo startupInfo) {
  final context = StartupContextImpl.from(startupInfo);
  return ComponentContext(
    svc: context.incoming,
    outgoing: context.outgoing,
  );
}
```


