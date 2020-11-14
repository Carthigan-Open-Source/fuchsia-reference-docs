
# message property

    *<Null safety>*


[Message](../../package-fidl_fidl/Message-class.md) message
  



## Implementation

```dart
Message get message {
  final ByteData trimmed = ByteData.view(data.buffer, 0, _extent);
  return Message(trimmed, _handles);
}
```


