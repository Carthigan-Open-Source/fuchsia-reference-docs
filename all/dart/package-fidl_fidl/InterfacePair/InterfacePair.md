
# InterfacePair&lt;T> constructor




InterfacePair&lt;T>()


## Implementation

```dart
InterfacePair() {
  ChannelPair pair = ChannelPair();
  request = InterfaceRequest&lt;T&gt;(pair.first);
  handle = InterfaceHandle&lt;T&gt;(pair.second);
}
```


