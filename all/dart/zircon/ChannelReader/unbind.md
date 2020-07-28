
# unbind method



[Channel](../../zircon/Channel-class.md) unbind
()



## Implementation

```dart
Channel unbind() {
  if (!isBound) {
    throw ZirconApiError(&#39;ChannelReader is not bound&#39;);
  }
  _waiter?.cancel();
  final Channel result = _channel;
  _channel = null;
  return result;
}
```


