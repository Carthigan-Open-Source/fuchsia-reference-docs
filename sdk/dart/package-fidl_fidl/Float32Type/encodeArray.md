
# encodeArray method

    *<Null safety>*

- @override

void encodeArray
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, List&lt;double> value, int offset)
_override_


## Implementation

```dart
@override
void encodeArray(Encoder encoder, List<double> value, int offset) {
  _copyFloat32(encoder.data, value, offset);
}
```


