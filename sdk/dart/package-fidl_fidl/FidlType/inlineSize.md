


# inlineSize method








int inlineSize
([WireFormat](../../package-fidl_fidl/WireFormat-class.md) wireFormat)








## Implementation

```dart
int inlineSize(WireFormat wireFormat) {
  switch (wireFormat) {
    case WireFormat.v1:
      return inlineSizeV1;
    case WireFormat.v2:
      return inlineSizeV2;
    default:
      throw FidlError('unknown wire format');
  }
}
```







