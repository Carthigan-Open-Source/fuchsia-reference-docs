


# requestInlineSize method








int requestInlineSize
([WireFormat](../../package-fidl_fidl/WireFormat-class.md) wireFormat)








## Implementation

```dart
int requestInlineSize(WireFormat wireFormat) {
  switch (wireFormat) {
    case WireFormat.v1:
      return requestInlineSizeV1;
    case WireFormat.v2:
      return requestInlineSizeV2;
    default:
      throw FidlError('unknown wire format');
  }
}
```







