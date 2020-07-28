
# decode method


- @override

T decode
([Decoder](../../package-fidl_fidl/Decoder-class.md) decoder, [int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) offset)
_override_


## Implementation

```dart
@override
T decode(Decoder decoder, int offset) {
  final int argc = members.length;
  final List&lt;Object&gt; argv = List&lt;Object&gt;(argc);
  for (int i = 0; i &lt; argc; ++i) {
    argv[i] = members[i].decode(decoder, offset);
  }
  return ctor(argv);
}
```


