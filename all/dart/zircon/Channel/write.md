
# write method



[int](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/int-class.html) write
([ByteData](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-typed_data/ByteData-class.html) data, [[List](https://api.dart.dev/dev/2.10.0-0.0.dev/dart-core/List-class.html)&lt;[Handle](../../zircon/Handle-class.md)> handles])



## Implementation

```dart
int write(ByteData data, [List&lt;Handle&gt; handles]) {
  if (handle == null) {
    return ZX.ERR_INVALID_ARGS;
  }

  return System.channelWrite(handle, data, handles);
}
```


