
# ReadResult constructor

    *<Null safety>*


const
ReadResult(int status, [ByteData bytes, int numBytes, List&lt;[Handle](../../zircon/Handle-class.md)> handles])


## Implementation

```dart
const ReadResult(final int status, [this.bytes, this.numBytes, this.handles])
    : super(status);
```


