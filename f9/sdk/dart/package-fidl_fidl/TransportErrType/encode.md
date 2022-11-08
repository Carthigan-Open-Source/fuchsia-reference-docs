


# encode method







- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, [TransportErr](../../package-fidl_fidl/TransportErr.md) value, int offset, int depth)

_<span class="feature override">override</span>_






## Implementation

```dart
@override
void encode(Encoder encoder, TransportErr value, int offset, int depth) {
  int ordinal;
  switch (value) {
    case TransportErr.unknownMethod:
      ordinal = -2;
  }
  Int32Type().encode(encoder, ordinal, offset, depth);
}
```







