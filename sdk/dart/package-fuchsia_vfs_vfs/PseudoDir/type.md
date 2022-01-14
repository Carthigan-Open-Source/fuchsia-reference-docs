


# type method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

int type
()

_override_



<p>Should be one of</p>
<p>direntTypeUnknown
direntTypeDirectory
direntTypeBlockDevice
direntTypeFile
direntTypeSocket
direntTypeService</p>
<p>These are defined in fuchsia.io.</p>



## Implementation

```dart
@override
int type() {
  return direntTypeDirectory;
}
```







