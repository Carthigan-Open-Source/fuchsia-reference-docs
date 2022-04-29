


# responseInlineSize method








int responseInlineSize
([WireFormat](../../package-fidl_fidl/WireFormat.md) wireFormat)








## Implementation

```dart
int responseInlineSize(WireFormat wireFormat) {
  switch (wireFormat) {
    case WireFormat.v1:
    // Old versions of the C-bindings are sending V2-compatible messages
    // with the V1 header.
    case WireFormat.v2:
      return responseInlineSizeV2;
    default:
      throw FidlError('unknown wire format');
  }
}
```







