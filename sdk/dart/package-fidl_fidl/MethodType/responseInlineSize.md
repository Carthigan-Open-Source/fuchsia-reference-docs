


# responseInlineSize method








int responseInlineSize
([WireFormat](../../package-fidl_fidl/WireFormat-class.md) wireFormat)








## Implementation

```dart
int responseInlineSize(WireFormat wireFormat) {
  switch (wireFormat) {
    case WireFormat.v1:
      return responseInlineSizeV1;
    case WireFormat.v2:
      return responseInlineSizeV2;
    default:
      throw FidlError('unknown wire format');
  }
}
```







