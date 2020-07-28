
# encode method


- @override

void encode
([Encoder](../../package-fidl_fidl/Encoder-class.md) encoder, T value, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
void encode(Encoder encoder, T value, int offset) {
  final int count = members.length;
  final List&lt;Object&gt; values = value.$fields;
  if (values.length != count) {
    throw FidlError(
        &#39;Unexpected number of members for $T. Expected $count. Got ${values.length}&#39;);
  }
  for (int i = 0; i &lt; count; ++i) {
    members[i].encode(encoder, values[i], offset);
  }
}
```


