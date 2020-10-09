
# Channel.fromFile constructor




Channel.fromFile([String](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/String-class.html) path)

<p>Gets a Channel for accessing the file at <code>path</code>.</p>
<p>The returned Channel supports read-only fdio operations on the file.</p>

## Implementation

```dart
factory Channel.fromFile(String path) {
  HandleResult r = System.channelFromFile(path);
  if (r.status != ZX.OK) {
    throw ZxStatusException(r.status, getStringForStatus(r.status));
  }
  return Channel(r.handle);
}
```


