
# bind method

    *<Null safety>*


void bind
([Channel](../../zircon/Channel-class.md) channel)



## Implementation

```dart
void bind(Channel channel) {
  if (isBound) {
    throw ZirconApiError('ChannelReader is already bound.');
  }
  _channel = channel;
  _asyncWait();
}
```


