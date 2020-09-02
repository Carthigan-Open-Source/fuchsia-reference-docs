
# type method


- @override

[int](https://api.dart.dev/dev/2.10.0-79.0.dev/dart-core/int-class.html) type
()
_override_

<p>Should be one of</p>
<p>direntTypeUnknown
direntTypeDirectory
direntTypeBlockDevice
direntTypeFile
direntTypeSocket
direntTypeService</p>
<p>These are defined in io.fidl.</p>

## Implementation

```dart
@override
int type() {
  return direntTypeDirectory;
}
```


