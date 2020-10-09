
# FakeVmoHolder constructor




FakeVmoHolder([int](https://api.dart.dev/dev/2.11.0-190.0.dev/dart-core/int-class.html) size)

<p>Creates a new <a href="../../package-fuchsia_inspect_testing/FakeVmoHolder-class.md">FakeVmoHolder</a> of the given size.</p>

## Implementation

```dart
FakeVmoHolder(this.size) : bytes = Uint8List(size).buffer.asByteData();
```


