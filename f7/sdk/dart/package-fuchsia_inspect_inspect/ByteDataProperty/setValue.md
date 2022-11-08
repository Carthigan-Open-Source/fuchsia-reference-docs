


# setValue method




    *[<Null safety>](https://dart.dev/null-safety)*



- @override

void setValue
(ByteData value)

_inherited_



<p>Sets the value of this <code>Property</code>.</p>



## Implementation

```dart
@override
void setValue(T value) {
  _writer?.setBufferProperty(index, value);
}
```







