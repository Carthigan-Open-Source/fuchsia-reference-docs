
# encode method

    *<Null safety>*

- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T? value, int offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T? value, int offset) {
  if (value == null) {
    encoder.encodeUint64(kAllocAbsent, offset);
  } else {
    encoder.encodeUint64(kAllocPresent, offset);
    int childOffset = encoder.alloc(element.encodingInlineSize());
    element.encode(encoder, value, childOffset);
    encoder.allocComplete();
  }
}
```


