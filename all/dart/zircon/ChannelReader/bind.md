
# bind method



void bind
([Channel](../../zircon/Channel-class.md) channel)



## Implementation

```dart
void bind(Channel channel) {
  if (isBound) {
    throw ZirconApiError(&#39;ChannelReader is already bound.&#39;);
  }
  _channel = channel;
  _asyncWait();
}
```


