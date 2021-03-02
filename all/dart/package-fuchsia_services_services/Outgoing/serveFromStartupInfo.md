
# serveFromStartupInfo method

    *<Null safety>*


void serveFromStartupInfo
()


<p>Serves root dir to the out/ directory.</p>
<p>This method should be called after all public services are added and may
only be called once.</p>

## Implementation

```dart
void serveFromStartupInfo() {
  if (_isServingStartupInfo) {
    throw Exception(
        'Attempted to call Outgoing.serveFromStartupInfo after serving. Ensure that Outgoing.serveFromStartupInfo is not called multiple times.');
  }
  // No-op for now since StartupContext is already serving /out.
  _isServingStartupInfo = true;
}
```


