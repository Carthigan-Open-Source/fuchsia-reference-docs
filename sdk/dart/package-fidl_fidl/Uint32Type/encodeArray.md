
# encodeArray method

    *<Null safety>*

- @override

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, List&lt;int> value, int offset)
_override_


## Implementation

```dart
@override
void encodeArray(Encoder encoder, List<int> value, int offset) {
  _copyUint32(encoder.data, value, offset);
}
```


