


# InterfacePair&lt;T> constructor







InterfacePair&lt;T>()





## Implementation

```dart
InterfacePair() {
  ChannelPair pair = ChannelPair();
  request = InterfaceRequest<T>(pair.first);
  handle = InterfaceHandle<T>(pair.second);
}
```







